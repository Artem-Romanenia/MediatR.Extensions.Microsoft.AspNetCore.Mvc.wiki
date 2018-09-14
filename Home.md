**MediatR.Extensions.Microsoft.AspNetCore.Mvc** is the extension that marries MediatR to ASP.NET Core in a way that keeps MediatR totally agnostic of how it is being used, while providing you with tools to shorten the amount of repetitive Mvc controller-related code to a minimun.

Easily configurable, it wraps each MediatR request in a generic controller and provides numerous extension points.

If you want to see an application of this extension in more or less real life example, go [here](https://github.com/Artem-Romanenia/ContosoUniversityDotNetCore/tree/mediatr-mvc-extension).

# Getting Started

Add [NuGet package](https://www.nuget.org/packages/MediatR.Extensions.Microsoft.AspNetCore.Mvc) to your ASP.NET Core project first:

`Install-Package MediatR.Extensions.Microsoft.AspNetCore.Mvc`

All configuration happens in your `Startup.ConfigureServices(IServiceCollection services)` method, which, let assume, initially looks like this:

```csharp
public void ConfigureServices(IServiceCollection services)
{
    services.AddMediatR(); //Registers IMediator, ServiceFactory, and request handlers

    services.AddMvc();
}
```

To add generic controller to ASP.NET Core, from which all concrete controllers for all MediatR requests will be constructed,
use `IMvcBuilder.AddMediatrMvcGenericController()` method:

```csharp
public void ConfigureServices(IServiceCollection services)
{
    services.AddMediatR();

    services.AddMvc().AddMediatrMvcGenericController(services);
}
```

Note that you pass `services` to `AddMediatrMvcGenericController()`, that is because MediatR.Extensions.Microsoft.AspNetCore.Mvc relies on you to register all necessary RequestHandlers first. It then takes every service of type `IRequestHandler<,>` or `IRequestHandler<>` from `IServiceCollection` and registers dedicated controller in ASP.NET Core ApplicationPartManager for it's request.

The second thing you need to do is to register the default MediatR Mvc convention, which will give somewhat acceptable endpoint Urls, with an `MvcOptions.AddMediatrMvcConvention()` call:

```csharp
public void ConfigureServices(IServiceCollection services)
{
    services.AddMediatR();

    services.AddMvc(o => o.AddMediatrMvcConvention()).AddMediatrMvcGenericController(services);
}
```

Given that you're using default ASP.NET Core route, and one of your requests is called GetTopTenBooksRequest, your default url to this request endpoint will be `http://[baseurl]/GetTopTenBooksRequest`

# Controller Name

If you don't want your controllers to be named directly after requests they wrap, you can inherit from `MediatrMvcConvention` class and override `ProvideControllerName` method:

```csharp
public void ConfigureServices(IServiceCollection services)
{
    services.AddMediatR();

    services.AddMvc(o => o.AddMediatrMvcConvention(new GenericApiConvention()))
        .AddMediatrMvcGenericController(services);
}

public class GenericApiConvention : MediatrMvcConvention
{
    protected override string ProvideControllerName(Type requestType)
    {
        return requestType.Name.Replace("Request", string.Empty);
    }
}
```

Given that you're using default ASP.NET Core route, and one of your requests is called GetTopTenBooksRequest, url to this request endpoint will be `http://[baseurl]/GetTopTenBooks` in this case.

# Action Name

Default action name in generic Mediatr Mvc controller is `Index`. If you want it named differently, you can inherit from `MediatrMvcConvention` and override `ProvideActionName` method. Let consider following example:

```csharp
namespace Test.EntityA
{
    public class GetById : IRequest<IList<EntityAModel>> { ... }
    public class Create : IRequest<int>{ ... }
    public class Edit: IRequest { ... }
    public class Delete: IRequest { ... }
}
```

If you had tradional mvc controller, it would look something like this:

```csharp
public class EntityAController : Controller
{
    private IMediator _mediator;

    public EntityAController(IMediator mediator) { _mediator = mediator; }

    public IActionResult GetById(GetById request)
        => Json(await _mediator.Send(request));

    public IActionResult Create(Create request)
        => Json(await _mediator.Send(request));

    public IActionResult Edit(Edit request)
        => Json(await _mediator.Send(request));

    public IActionResult Delete(Delete request)
        => Json(await _mediator.Send(request));
}
```

With Mediatr Mvc, what you have to do is to use following convention:

```csharp
public class GenericApiConvention : MediatrMvcConvention
{
    protected override string ProvideControllerName(Type requestType)
    {
        return requestType.Namespace.Split('.').Last(); //Returns EntityA
    }

    protected override string ProvideActionName(Type requestType, MethodInfo action)
    {
        return requestType.Name; //Returns GetById, Create, Edit, Delete
    }
}
```

Mediatr Mvc will create four generic controllers named `EntityA`, and each will have action named after corresponding request. From Web API point of view, it will be indistinguishable from previous example.

# Http Method Constraints

Exposing your set of MediatR requests to Web, it's natural to want to constraint Queries to `GET`, and Commands to `POST` http requests.

With MediatR.Extensions.Microsoft.AspNetCore.Mvc it can be done by inheriting from `MediatrMvcConvention` class and overriding `ClassifyRequestType` method.

This method accepts `Type` of MediatR request and returns `RequestType` enum value. The classification, for example, can be done based on request naming convention, request namespace, or intermediate interfaces or classes in your request class hierarchy:

```csharp
public void ConfigureServices(IServiceCollection services)
{
    services.AddMediatR();

    services.AddMvc(o => o.AddMediatrMvcConvention(new GenericApiConvention()))
        .AddMediatrMvcGenericController(services);
}

public class GenericApiConvention : MediatrMvcConvention
{
    protected override RequestType? ClassifyRequestType(Type requestType)
    {
        if (requestType.Namespace.EndsWith("Queries"))
            return RequestType.Query; //GET
        else if (requestType.Namespace.EndsWith("Commands"))
            return RequestType.Command; //POST

        return null; //Http Method constraints will not be applied
    }
}
```

Given that, MediatR Mvc convention will add appropriate `HttpMethodActionConstraint` to every action of each Mediatr Mvc controller.

# Generic Controller extension

Basic generic controller for MediatR is very simple:

```csharp
public class MediatrMvcGenericController<TRequest, TResponse> : Controller where TRequest : IRequest<TResponse>
{
    private readonly IMediator _mediator;

    public MediatrMvcGenericController(IMediator mediator)
    {
        _mediator = mediator;
    }

    public virtual async Task<IActionResult> Index(TRequest request)
    {
        var response = await _mediator.Send(request);

        return Json(response);
    }
}
```

Inheriting this class provides many extension points:

```csharp
[Route("api/[controller]")]
[AllowAnonymous]
public class GenericApiController<TRequest, TResponse> : MediatrMvcGenericController<TRequest, TResponse> where TRequest : IRequest<TResponse>
{
    public GenericApiController(IMediator mediator) : base(mediator)
    { }

    public override async Task<IActionResult> Index(TRequest request)
    {
        if (request == null)
            //Handle empty request

        return await base.Index(request);
    }

    public override void OnActionExecuting(ActionExecutingContext context)
    {
        //Do stuff
        base.OnActionExecuting(context);
    }

    public override void OnActionExecuted(ActionExecutedContext context)
    {
        //Do other stuff
        base.OnActionExecuted(context);
    }
}
```

Once you're done with your extended generic controller, you will have to provide its type to `IMvcBuilder.AddMediatrMvcGenericController()` call:

```csharp
public void ConfigureServices(IServiceCollection services)
{
    services.AddMediatR();

    services.AddMvc(o => o.AddMediatrMvcConvention())
        .AddMediatrMvcGenericController(services, typeof(GenericApiController<,>)));
}
```

You can go further than that and pass `provideGenericControllerType` callback instead of just type:

```csharp
public void ConfigureServices(IServiceCollection services)
{
    services.AddMediatR();

    services.AddMvc(o => o.AddMediatrMvcConvention())
        .AddMediatrMvcGenericController(services, ProvideGenericControllerType));
}

private Type ProvideGenericControllerType(Type requestType)
{
    if (requestType.Namespace.EndsWith("Queries"))
        return typeof(GenericApiGetController<,>);
    else if (requestType.Namespace.EndsWith("Commands"))
        return typeof(GenericApiPostController<,>);

    throw new Exception("That's not supposed to be there!");
}
```

Another option is to inherit from `MediatrMvcFeatureProvider` and override `ProvideGenericControllerType` method:

```csharp
public void ConfigureServices(IServiceCollection services)
{
    services.AddMediatR();

    services.AddMvc(o => o.AddMediatrMvcConvention())
        .AddMediatrMvcGenericController(new GenericApiControllerFeatureProvider(services));
}

public class GenericApiControllerFeatureProvider : MediatrMvcFeatureProvider
{
    public GenericApiControllerFeatureProvider(IServiceCollection services) : base(services)
    { }

    protected override Type ProvideGenericControllerType(Type requestType)
    {
        if (requestType.Namespace.EndsWith("Queries"))
            return typeof(GenericApiGetController<,>);
        else if (requestType.Namespace.EndsWith("Commands"))
            return typeof(GenericApiPostController<,>);

        throw new Exception("That's not supposed to be there!");
    }
}
```

# Manually handled requests discovery

If among all of your requests there is a couple that you want to handle in manually created controller/action, and therefor you don't want it to be exposed to web by MediatR.Extensions.Microsoft.AspNetCore.Mvc, those requests can be automatically discovered and ignored.
MediatR.Extensions.Microsoft.AspNetCore.Mvc will skip generic controller construction for a certain request if:

* You have a 'traditional' controller, which has an action that accepts `IRequest<TResponse>` object as a parameter.

```csharp
public IActionResult CustomAction(GetTopTenBooksRequest request)
{
    return new EmptyResult();
}
```

* You have a 'traditional' controller, which has an action decorated with `HandlesRequestAttribute`

```csharp
[HandlesRequest(typeof(GetTopTenBooksRequest))]
public IActionResult CustomAction()
{
    return new EmptyResult();
}
```

* If your case isn't covered by default behavior, you can inherit from `MediatrMvcFeatureProvider` class and override `ShouldSkip` method:

```csharp
public void ConfigureServices(IServiceCollection services)
{
    services.AddMediatR();

    services.AddMvc(o => o.AddMediatrMvcConvention())
        .AddMediatrMvcGenericController(new GenericApiControllerFeatureProvider(services));
}

public class GenericApiControllerFeatureProvider : MediatrMvcFeatureProvider
{
    public GenericApiControllerFeatureProvider(IServiceCollection services) : base(services)
    { }

    protected override bool ShouldSkip(Type requestType)
    {
        return requestType.Namespace.EndsWith("SpecialRequests");
    }
}
```

# Disable manually handled requests discovery

Handled request discovery is on by default. To disable it you have to pass `applySettings` callback to `IMvcBuilder.AddMediatrMvcGenericController()` call:

```csharp
public void ConfigureServices(IServiceCollection services)
{
    services.AddMediatR();

    services.AddMvc(o => o.AddMediatrMvcConvention())
        .AddMediatrMvcGenericController(services, settings => settings.DisableHandledRequestDiscovery());
}
```