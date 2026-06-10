# How it works

Let's walk through the process of using **AspectGenerator** to intercept method calls in a C# project.

## Create a new project

AspectTest.csproj:

```xml
<Project Sdk="Microsoft.NET.Sdk">
    <PropertyGroup>
        <OutputType>Exe</OutputType>
        <TargetFramework>net10.0</TargetFramework>
        <ImplicitUsings>enable</ImplicitUsings>
        <Nullable>enable</Nullable>
    </PropertyGroup>
</Project>
```

Program.cs:

```csharp
A.InterceptableMethod();

static class A
{
    public static void InterceptableMethod()
    {
        // This method just prints "interceptable" to console.
        //
        Console.WriteLine("interceptable");
    }
}
```

Run the program and see the output:

```
interceptable
```

## Use InterceptsLocation attribute

Now let's add `InterceptsLocation` attribute to intercept the call to `InterceptableMethod`.

Modified project file:

```xml
<Project Sdk="Microsoft.NET.Sdk">
    <PropertyGroup>
        <OutputType>Exe</OutputType>
        <TargetFramework>net10.0</TargetFramework>
        <ImplicitUsings>enable</ImplicitUsings>
        <Nullable>enable</Nullable>

        <-- Add this line. -->
        <InterceptorsNamespaces>$(InterceptorsNamespaces);Interceptors</InterceptorsNamespaces>
    </PropertyGroup>
</Project>
```

Program.cs:

```cs
A.InterceptableMethod();

static class A
{
    public static void InterceptableMethod()
    {
        Console.WriteLine("interceptable");
    }
}

namespace Interceptors
{
    using System.Runtime.CompilerServices;

    class B
    {
        // This method will be called instead of `InterceptableMethod`.
        // 'InterceptsLocation' attribute tells compiler to replace call to `InterceptableMethod`
        // with call to `InterceptorMethod`.
        //
        [InterceptsLocation(version: 1, data: "...")]
        public static void InterceptorMethod()
        {
            Console.WriteLine("interceptor");
        }
    }
}

// For now we have to define `InterceptsLocation` attribute ourselves.
//
namespace System.Runtime.CompilerServices
{
    [AttributeUsage(AttributeTargets.Method, AllowMultiple = true)]
    file sealed class InterceptsLocationAttribute(int version, string data) : Attribute
    {
    }
}
```

Now, when you run the program, you should see a different output:

```
interceptor
```

> [!NOTE]
> When the compiler encounters the `InterceptsLocation` attribute, it replaces the call to `InterceptableMethod` with a call to `InterceptorMethod`.

## Use AspectGenerator

The `InterceptsLocation` attribute is designed to be used by **source generators** only. 
It takes an opaque location payload as parameters, so it is not practical to use it directly.
Source generators should obtain this payload from Roslyn with `SemanticModel.GetInterceptableLocation(...)`.

AspectGenerator (AG) is one such source generators.

Let's modify our project to utilize AG:

```xml
<Project Sdk="Microsoft.NET.Sdk">
    <PropertyGroup>
        <OutputType>Exe</OutputType>
        <TargetFramework>net10.0</TargetFramework>
        <ImplicitUsings>enable</ImplicitUsings>
        <Nullable>enable</Nullable>

        <!-- Add this line. -->
        <InterceptorsNamespaces>$(InterceptorsNamespaces);AspectGenerator</InterceptorsNamespaces>

        <!-- Add these lines if you want to see generated code. -->
        <EmitCompilerGeneratedFiles>true</EmitCompilerGeneratedFiles>
        <CompilerGeneratedFilesOutputPath>$(BaseIntermediateOutputPath)\GeneratedFiles</CompilerGeneratedFilesOutputPath>
    </PropertyGroup>

    <ItemGroup>
        <!-- Add AG package. -->
        <PackageReference Include="AspectGenerator" Version="0.1.0-preview" />
    </ItemGroup>
</Project>
```

When you add AG package to your project, it generates the `Aspect` attribute and support classes. Fully generated code can be found [here](https://github.com/igor-tkachev/AspectGenerator/blob/master/Examples/TransactionAspect/obj/GeneratedFiles/AspectGenerator/AspectGenerator.AspectSourceGenerator/AspectAttribute.g.cs).

Now you can define your own aspects which are just attributes decorated with the `Aspect` attribute.

```cs
A.InterceptableMethod();

static class A
{
    // Use your aspect.
    //
    [Aspects.Intercept]
    public static void InterceptableMethod()
    {
        Console.WriteLine("interceptable");
    }
}

namespace Aspects
{
    using AspectGenerator;

    // Define your own aspect.
    //
    [Aspect(
        OnBeforeCall = nameof(OnBeforeCall)
        )]
    class InterceptAttribute : Attribute
    {
        public static void OnBeforeCall(InterceptInfo info)
        {
            Console.WriteLine("aspected");
            info.InterceptResult = InterceptResult.Return;
        }
    }
}
```

Now you should see the following output:

```
aspected
```

AG generates interceptor methods decorated with `InterceptsLocation` attribute for each method decorated with `Intercept` attribute. You can find the generated code in `obj/GeneratedFiles/AspectGenerator/AspectGenerator.AspectSourceGenerator/Interceptors.g.cs` file:

```cs
// <auto-generated/>
#pragma warning disable
#nullable enable

using System;

using SR  = System.Reflection;
using SLE = System.Linq.Expressions;
using SCG = System.Collections.Generic;

namespace AspectGenerator
{
    using AspectGenerator = AspectGenerator;

    static partial class Interceptors
    {
        static SR.MethodInfo GetMethodInfo(SLE.Expression expr)
        {
            return expr switch
            {
                SLE.MethodCallExpression mc => mc.Method,
                _                           => throw new InvalidOperationException()
            };
        }

        static SR.MethodInfo MethodOf<T>(SLE.Expression<Func<T>> func) => GetMethodInfo(func.Body);
        static SR.MethodInfo MethodOf   (SLE.Expression<Action>  func) => GetMethodInfo(func.Body);

        static SR. MemberInfo                 InterceptableMethod_Interceptor_MemberInfo        = MethodOf(() => A.InterceptableMethod());
        static SCG.Dictionary<string,object?> InterceptableMethod_Interceptor_AspectArguments_0 = new()
        {
        };
        //
        /// <summary>
        /// Intercepts A.InterceptableMethod().
        /// </summary>
        //
        // Intercepts A.InterceptableMethod().
        [global::System.Runtime.CompilerServices.InterceptsLocationAttribute(1, "...")]
        //
        [System.Runtime.CompilerServices.CompilerGenerated]
        public static void InterceptableMethod_Interceptor()
        {
            // Aspects.InterceptAttribute
            //
            var __info__0 = new AspectGenerator.InterceptInfo<AspectGenerator.Void>
            {
                MemberInfo      = InterceptableMethod_Interceptor_MemberInfo,
                AspectType      = typeof(Aspects.InterceptAttribute),
                AspectArguments = InterceptableMethod_Interceptor_AspectArguments_0,
            };

            Aspects.InterceptAttribute.OnBeforeCall(__info__0);

            if (__info__0.InterceptResult != AspectGenerator.InterceptResult.Return)
            {
                A.InterceptableMethod();
            }
        }
    }
}

```

# Creating your own aspect

## `InterceptInfo<T>`

The `InterceptInfo` class contains information about the intercepted method. It has the following properties:

| `InterceptInfo` Properties | Description                                                        | Type                       |
| ----------------- | --------------------------------------------------------------------------- | -------------------------- |
| `IntercepType`    | The type of the interception. See below for more information.               | InterceptType              |
| `InterceptResult` | The result of the interception. See below for more information.             | InterceptResult            |
| `Exception`       | The exception thrown by the intercepted method.                             | Exception?                  |
| `MemberInfo`      | The `MethodInfo` object of the intercepted method.                          | MemberInfo                 |
| `MethodArguments` | The array of the intercepted method arguments.                              | object?[]?                 |
| `AspectType`      | The `Type` object of the aspect.                                            | Type                       |
| `AspectArguments` | The dictionary of aspect arguments.                                         | Dictionary<string,object?> |
| `PreviousInfo`    | The previous `InterceptInfo` object if more than one aspect is specified.   | InterceptInfo?             |
| `Tag`             | The tag object. You can use it to pass information between aspect methods.  | object?                    |

The `InterceptInfo<T>` class is a generic version of the `InterceptInfo` class. It has the following additional properties:

| InterceptInfo\<T\> | Description                                 | Type |
| ------------------ | ------------------------------------------- | ---- |
| `ReturnValue`      | The return value of the intercepted method. | T    |

> [!NOTE]
> If you want to change the return value of the intercepted method, you should use the generic version of the `InterceptInfo` class.

## Aspect attribute

AG generates the `Aspect` attribute and support classes for you.

> [!TIP]
> If you want to see the generated code, add the following lines to your project file:
>
> ```xml
> <PropertyGroup>
>     <!-- Add these lines if you want to see generated code. -->
>     <EmitCompilerGeneratedFiles>true</EmitCompilerGeneratedFiles>
>     <CompilerGeneratedFilesOutputPath>$(BaseIntermediateOutputPath)\GeneratedFiles</CompilerGeneratedFilesOutputPath>
> </PropertyGroup>
> ```
>
> Now you can find the generated code in `obj/GeneratedFiles/AspectGenerator/AspectGenerator.AspectSourceGenerator/AspectAttribute.g.cs` file.

### Controlling the interception process

The `Aspect` attribute allows you to specify the following methods to control the interception process:

| Method                | Description                                               | Type      |
| --------------------- | --------------------------------------------------------- | --------- |
| `OnInit`              | Called when the method interception is initialized.       | string?   |
| `OnUsing(Async)`      | Called to wrap the intercepted method in a `using` block. | string?   |
| `OnBeforeCall(Async)` | Called before the intercepted method is called.           | string?   |
| `OnCall`              | Called instead of the intercepted method.                 | string?   |
| `OnAfterCall(Async)`  | Called after the intercepted method is called.            | string?   |
| `OnCatch(Async)`      | Called when the intercepted method throws an exception.   | string?   |
| `OnFinally(Async)`    | Called when the intercepted method exits.                 | string?   |
| `InterceptMethods`    | Specifies which methods to intercept.                     | string[]? |

To specify a method, just set the corresponding property of the `Aspect` attribute:

```cs
[Aspect(
    OnBeforeCall = nameof(OnBeforeCall)
    )]
[AttributeUsage(AttributeTargets.Method, AllowMultiple = true)]
class InterceptAttribute : Attribute
{
    public static void OnBeforeCall(InterceptInfo info)
    {
        Console.WriteLine("aspected");
    }
}
```

You can specify one or more methods. If you specify more than one method, they will be called in the the folowing order:

```cs
public static int InterceptableMethod_Interceptor()
{
    // Aspects.MyAspectAttribute
    //
    var __info__0 = new AspectGenerator.InterceptInfo<int>
    {
        MemberInfo      = InterceptableMethod_Interceptor_MemberInfo,
        AspectType      = typeof(Aspects.MyAspectAttribute),
        AspectArguments = InterceptableMethod_Interceptor_AspectArguments_0,
    };

    __info__0 = Aspects.MyAspectAttribute.OnInit(__info__0);                        // OnInit

    using (Aspects.MyAspectAttribute.OnUsing(__info__0))                            // OnUsing
    {
        try
        {
            Aspects.MyAspectAttribute.OnBeforeCall(__info__0);                      // OnBeforeCall

            if (__info__0.InterceptResult != AspectGenerator.InterceptResult.Return)
            {
                __info__0.ReturnValue = A.InterceptableMethod();

                Aspects.MyAspectAttribute.OnAfterCall(__info__0);                   // OnAfterCall
            }
        }
        catch (Exception __ex__)
        {
            __info__0.Exception       = __ex__;
            __info__0.InterceptResult = AspectGenerator.InterceptResult.ReThrow;

            Aspects.MyAspectAttribute.OnCatch(__info__0);                           // OnCatch

            if (__info__0.InterceptResult == AspectGenerator.InterceptResult.ReThrow)
                throw;
        }
        finally
        {
            Aspects.MyAspectAttribute.OnFinally(__info__0);                         // OnFinally
        }
    }

    return __info__0.ReturnValue;
}
```

#### Asynchronous methods

You can specify asynchronous methods as well:

```cs
public static async System.Threading.Tasks.Task<int> InterceptableMethodAsync_Interceptor()
{
    // Aspects.MyAspectAttribute
    //
    var __info__0 = new AspectGenerator.InterceptInfo<int>
    {
        MemberInfo      = InterceptableMethodAsync_Interceptor_MemberInfo,
        AspectType      = typeof(Aspects.MyAspectAttribute),
        AspectArguments = InterceptableMethodAsync_Interceptor_AspectArguments_0,
    };

    __info__0 = Aspects.MyAspectAttribute.OnInit(__info__0);

    await using (Aspects.MyAspectAttribute.OnUsingAsync(__info__0))
    {
        try
        {
            await Aspects.MyAspectAttribute.OnBeforeCallAsync(__info__0);

            if (__info__0.InterceptResult != AspectGenerator.InterceptResult.Return)
            {
                __info__0.ReturnValue = await A.InterceptableMethodAsync();

                await Aspects.MyAspectAttribute.OnAfterCallAsync(__info__0);
            }
        }
        catch (Exception __ex__)
        {
            __info__0.Exception       = __ex__;
            __info__0.InterceptResult = AspectGenerator.InterceptResult.ReThrow;

            await Aspects.MyAspectAttribute.OnCatchAsync(__info__0);

            if (__info__0.InterceptResult == AspectGenerator.InterceptResult.ReThrow)
                throw;
        }
        finally
        {
            await Aspects.MyAspectAttribute.OnFinallyAsync(__info__0);
        }
    }

    return __info__0.ReturnValue;
}
```

If you specify regular method and you do not specify asynchronous methods, AG will generate call to regular methods instead.

#### OnInit

The `OnInit` method is called when the method interception is initialized. You can use it to initialize or recreate provided `InterceptorInfo` object. As you can see from the generated code, the `OnInit` method is called as a static method of the aspect class and should have the following signature:

```cs
public static InterceptInfo<T> OnInit<T>(InterceptInfo<T> info);
```

#### OnUsing(Async)

The `OnUsing` method is called to wrap the intercepted method in a `using` block. The `OnUsing` method is called as a static method of the aspect class and should have the following signatures:

```cs
public static IDisposable? OnUsing(InterceptInfo info);
// or
public static IDisposable? OnUsing<T>(InterceptInfo<T> info);
```

Also you can define more than one generic version of the `OnUsing` method for different types:

```cs
public static IDisposable? OnUsing<T>(InterceptInfo<T> info);

public static IDisposable? OnUsing<int>(InterceptInfo<int> info);

public static IDisposable? OnUsing<string>(InterceptInfo<string> info);
```

In this case, the compiler will choose the most specific version of the `OnUsing` method.

Asynchronous version of the `OnUsing` method has the following signatures:

```cs
public static IAsyncDisposable? OnUsingAsync<T>(InterceptInfo<T> info);
```

#### OnBeforeCall(Async)

The `OnBeforeCall` method is called before the intercepted method is called. The `OnBeforeCall` method is called as a static method of the aspect class and should have the following signatures:

```cs
public static void OnBeforeCall(InterceptInfo info);

public static void OnBeforeCall<T>(InterceptInfo<T> info);

public static Task OnBeforeCallAsync(InterceptInfo info)

public static Task OnBeforeCallAsync<T>(InterceptInfo<T> info)
```

You can also define specific generic versions of the `OnBeforeCall` method for different types.

> [!NOTE]
> This method can change the `InterceptResult` property of the `InterceptInfo` object to control the interception process. If you set the `InterceptResult` property to `InterceptResult.Return`, the intercepted method will not be called and the `OnAfterCall` method will not be called either.

#### OnCall

The `OnCall` method is called instead of the intercepted method. The `OnCall` method is called as a static method of the aspect class and should have the signatures similar to the intercepted method. If you do not specify the `OnCall` method, the intercepted method will be called instead.

#### OnAfterCall(Async)

The `OnAfterCall` method is called after the intercepted method is called. The `OnAfterCall` method is called as a static method of the aspect class and should have the following signatures:

```cs
public static void OnAfterCall(InterceptInfo info);

public static void OnAfterCall<T>(InterceptInfo<T> info);

public static Task OnAfterCallAsync(InterceptInfo info)

public static Task OnAfterCallAsync<T>(InterceptInfo<T> info)
```

You can also define specific generic versions of the `OnAfterCall` method for different types.

#### OnCatch(Async)

The `OnCatch` method is called when the intercepted method throws an exception. The `OnCatch` method is called as a static method of the aspect class and should have the following signatures:

```cs
public static void OnCatch(InterceptInfo info);

public static void OnCatch<T>(InterceptInfo<T> info);

public static Task OnCatchAsync(InterceptInfo info)

public static Task OnCatchAsync<T>(InterceptInfo<T> info)
```

You can also define specific generic versions of the `OnCatch` method for different types.

> [!NOTE]
> This method can change the `InterceptResult` property of the `InterceptInfo` object to control the interception process. If you set the `InterceptResult` property to `InterceptResult.IgnoreThrow`, the exception will not be rethrown.

#### OnFinally(Async)

The `OnFinally` method is called when the intercepted method exits. The `OnFinally` method is called as a static method of the aspect class and should have the following signatures:

```cs
public static void OnFinally(InterceptInfo info);

public static void OnFinally<T>(InterceptInfo<T> info);

public static Task OnFinallyAsync(InterceptInfo info)

public static Task OnFinallyAsync<T>(InterceptInfo<T> info)
```

You can also define specific generic versions of the `OnFinally` method for different types.

#### InterceptMethods

Tipically, you do not need to specify the `InterceptMethods` property. 
AG will intercept all methods decorated with your aspects. 
However, you can specify the `InterceptMethods` property to intercept methods explicitly. 
The `InterceptMethods` property should contain the array of the method names to intercept.

```cs
[Aspect(
    OnAfterCall = nameof(OnAfterCall),
    InterceptMethods = new[]
    {
        "string.Substring(int)"
    }
)]
sealed class InterceptMethodsAttribute
{
    public static void OnAfterCall(InterceptInfo<string> info)
    {
        info.ReturnValue += " + InterceptMethods aspect.";
    }
}
```

Now the `Substring` method will be intercepted across the project and will return some unexpected results.

> [!WARNING]
> Disclaimer: this stunt is performed by a trained professionals. Please do not try this on production.

### Controlling the code generation

In addition, you can control the code generation process by specifying the following properties of the `Aspect` attribute:

| Property           | Description                                                                          | Type |
| ------------------ | ------------------------------------------------------------------------------------ | ---- |
| `PassArguments`    | Specifies whether to pass the intercepted method arguments to the aspect.            | bool |
| `UseInterceptType` | Specifies whether to use the `InterceptType` property of the `InterceptInfo` object. | bool |
| `UseInterceptData` | Specifies whether to use `struct InterceptData` or `class InterceptInfo` to pass information about the intercepted method. | bool |

#### PassArguments

The `PassArguments` property specifies whether to pass the intercepted method arguments to the aspect. 
If you set the `PassArguments` property to `true`, the `InterceptInfo` object will contain the `MethodArguments` property with the array of the intercepted method arguments.

```cs
public static string ArgumentsInMethod_Interceptor(string s, int i, in bool b, ref int? _)
{
    var __args__ = new object?[] { s, i, b, _ };                            // Prepare arguments

    // Aspects.ArgumentsAttribute
    //
    var __info__0 = new AspectGenerator.InterceptInfo<string>
    {
        MemberInfo      = ArgumentsInMethod_Interceptor_MemberInfo,
        AspectType      = typeof(Aspects.ArgumentsAttribute),
        AspectArguments = ArgumentsInMethod_Interceptor_AspectArguments_0,
        MethodArguments = __args__,                                         // Pass arguments
    };

    __info__0.ReturnValue = AspectGenerator.Tests.UnitTests.ArgumentsInMethod(s, i, in b, ref _);

    Aspects.ArgumentsAttribute.OnAfterCall(__info__0);

    return __info__0.ReturnValue;
}
```

#### UseInterceptType

The `UseInterceptType` property specifies whether to use the `InterceptType` property of the `InterceptInfo` object. If you set the `UseInterceptType` property to `true`, the `InterceptInfo` object will contain the `InterceptType` property with the type of the interception.

```cs
public static string ExtensionMethod_Interceptor(this AspectGenerator.Tests.UnitTests __this__, int value)
{
    // Aspects.TestAspectAttribute
    //
    var __info__0 = new AspectGenerator.InterceptInfo<string>
    {
        MemberInfo      = ExtensionMethod_Interceptor_MemberInfo,
        AspectType      = typeof(Aspects.TestAspectAttribute),
        AspectArguments = ExtensionMethod_Interceptor_AspectArguments_0,
    };

    __info__0.ReturnValue = AspectGenerator.Tests.TestCodeExtensions.ExtensionMethod(__this__, value);

    __info__0.InterceptType = AspectGenerator.InterceptType.OnAfterCall;    // Use InterceptType
    Aspects.TestAspectAttribute.OnAfterCall(__info__0);

    return __info__0.ReturnValue;
}
```

#### UseInterceptData

AG can provide information about the intercepted method in two ways: by using `struct InterceptData<T>` or by using `class InterceptInfo<T>`.
These data structures are similar except:

- `InterceptData<T>` is a `struct` and `InterceptInfo<T>` is a `class`.
- `InterceptData<T>` does not have the `PreviousInfo` property.
- `InterceptData<T>` does not have non-generic version.

Also you have to use `ref` keyword to specify `InterceptData<T>` as a parameter of the aspect method.

```cs
[Aspect(
    OnUsing          = nameof(OnUsing),
    OnUsingAsync     = nameof(OnUsingAsync),
    UseInterceptData = true
    )]
[AttributeUsage(AttributeTargets.Method, Inherited = false, AllowMultiple = true)]
sealed class UsingAttribute : Attribute
{
    public static IDisposable? OnUsing<T>(ref InterceptData<T> info)
    {
        return null;
    }

    public static IAsyncDisposable? OnUsingAsync<T>(ref InterceptData<T> info)
    {
        return null;
    }
}
```

By default AG uses `class InterceptInfo<T>` to pass information about the intercepted method. If you set the `UseInterceptData` property to `true`, AG will use `struct InterceptData<T>` instead.

This feature can be used to optimize the performance of the garbage collector. 
If you use `struct InterceptData<T>`, the `InterceptData<T>` object will be allocated on the stack and will be collected automatically when the method exits. 
If you use `class InterceptInfo<T>`, the `InterceptInfo<T>` object will be allocated on the heap and will be collected by the garbage collector.

## Configuration settings

By default, AG generates interceptors in the `AspectGenerator` namespace.
You can change this behavior by specifying the `AspectGeneratorInterceptorsNamespace` MSBuild property:

```xml
<Project Sdk="Microsoft.NET.Sdk">
    <PropertyGroup>
        <!-- Define your own namespace where AG will generate interceptors. -->
        <AspectGeneratorInterceptorsNamespace>MyInterceptors</AspectGeneratorInterceptorsNamespace>
        <AspectGeneratorDebuggerStepThrough>false</AspectGeneratorDebuggerStepThrough>
        <InterceptorsNamespaces>$(InterceptorsNamespaces);MyInterceptors</InterceptorsNamespaces>
    </PropertyGroup>
</Project>
```

You can also override AspectGenerator settings with a global assembly attribute. Attribute values have higher priority than MSBuild properties:

```csharp
using AspectGenerator;

[assembly: AspectGeneratorOptions(
    GenerateApi = true,
    PublicApi = false,
    DebuggerStepThrough = false,
    InterceptorsNamespace = "MyInterceptors")]
```

If `InterceptorsNamespace` is not listed in the compiler `InterceptorsNamespaces` property, AG reports a warning.

To make AG MSBuild properties visible to the source generator, include them in your project or central `Directory.Build.props`:

```xml
<Project>
    <ItemGroup>
        <CompilerVisibleProperty Include="AspectGeneratorGenerateApi" />
        <CompilerVisibleProperty Include="AspectGeneratorPublicApi" />
        <CompilerVisibleProperty Include="AspectGeneratorDebuggerStepThrough" />
        <CompilerVisibleProperty Include="AspectGeneratorInterceptorsNamespace" />
        <CompilerVisibleProperty Include="InterceptorsNamespaces" />
    </ItemGroup>
</Project>
```

## Cross-project interception

Source generators can generate code only for the project they are added to. However, you can use AG to intercept methods defined in other projects of your solution.
It can read parameters of your aspect attributes and generate code for them. But you need to define the same aspects in your current project as well.
You do not need to copy/paste the code of your aspects. Just add the file with your aspects to the current project as link.

## Creating Aspect Library

You can create an aspect library and use it in your projects. Just create a new project and add your aspects to it.
Then add the following lines to your aspect library project file:

```xml
<Project Sdk="Microsoft.NET.Sdk">
    <PropertyGroup>
        <!-- Generate AG API and make it public and visible to other projects. -->
        <AspectGeneratorGenerateApi>true</AspectGeneratorGenerateApi>
        <AspectGeneratorPublicApi>true</AspectGeneratorPublicApi>

        <InterceptorsNamespaces>$(InterceptorsNamespaces);AspectGenerator</InterceptorsNamespaces>
    </PropertyGroup>

    <ItemGroup>
		<PackageReference Include="AspectGenerator" Version="0.1.0-preview" />
    </ItemGroup>
</Project>
```

Reference your aspect library from your projects and add the following lines to your project file:

```xml
<Project Sdk="Microsoft.NET.Sdk">

    <PropertyGroup>
        <TargetFramework>net10.0</TargetFramework>
        <Nullable>enable</Nullable>

        <!-- Disable AG API generation and use API from the aspect library. -->
        <AspectGeneratorGenerateApi>false</AspectGeneratorGenerateApi>

        <InterceptorsNamespaces>$(InterceptorsNamespaces);AspectGenerator</InterceptorsNamespaces>
    </PropertyGroup>

    <ItemGroup>
        <ProjectReference Include="..\AspectLibrary\AspectLibrary.csproj" />

        <PackageReference Include="AspectGenerator" Version="0.1.0-preview" />
    </ItemGroup>
</Project>
```

# Copilot makes some fun

Here are some funny stuff generated by [GitHub Copilot](https://copilot.github.com/).
You do not need to follow these recommendations, they are not going to work anyway.

> [!TIP]
> If you want to intercept ***all methods in the project***, you can specify the `InterceptMethods` property with the `*` value.

Oh, yeah, it's true, once we start intercepting, we will never stop! Of course, we really need to intercept everything in this infinite universe!
