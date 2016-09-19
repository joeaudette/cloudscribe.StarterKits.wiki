cloudscribe is not an application framework, there are no base classes that you need to use when building your web applications, it is a set of component libraries with pre-built functionality that you can use to jump start your own projects. It saves you from needing to implement the same needed functionality over and over in every project.

[cloudscribe Core](https://github.com/joeaudette/cloudscribe) is the foundational set of components that provides multi tenant management of sites, users, and roles. To build your own features on cloudscribe core, you just add your own code to one of the starter kit projects, with your own controllers, views and other code that you write to build your own features. 

To take advantage of the multi-tenant capabilities provided by cloudscribe Core, you just need to tag your data with a tenant identifier so that you can retrieve data for the current tenant. You can name the field or property whatever you like since it is your code, but it should be at least 36 characters in length since cloudscribe Core uses 36 character guids as the tenant id. To get the current tenant id, you could add a reference to cloudscribe.Core.Models, and in your controllers add a constructor dependency on SiteSettings currentSite, so that it will get injected into your controller. Then you can access currentSite.Id to get the identifier that you should use when saving your tenant specific data.

To be even more loosely coupled you could define an interface in your own project, for example:

    public interface ITenantIdResolver
    {
        string GetTenantId();
    }

then you could implement a DefaultTenantId resolver for use in single tenant scenarios or scenarios where your code is used without cloudscribe Core.

    public class DefaultTenantIdResolver : ITenantIdResolver
    {
        public string GetTenantId()
        {
            return "default";
        }
    }

you would register this in Startup like this:

    services.AddScoped<ITenantIdResolver, DefaultTenantIdResolver>();

in this case since you are not using cloudscribe Core, you can just inject your DefaultTenantIdResolver and tag all your data with the id "default". You can use this approach to go ahead and build your feature without using cloudscribe Core, then later if you want to integrate it with cloudscribe Core, create another integration class library in your project so that your main feature project still doesn't need a direct reference to cloudscribe Core, it only needs a reference to your integration project and your integration project needs a reference to cloudscribe.Core.Models. Of course the main web application is the composition point where everything is tied together so it will need NuGet references to whatever cloudscribe components you want to use, but your main feature code can be in your own class libraries rather than in the main web application so your features don't need direct dependencies on cloudscribe components.

    using cloudscribe.Core.Models;
    namespace yourproject.cloudscribe.Integration
    public class CloudscribeTenantIdResolver : ITenantIdResolver
    {
        public CloudscribeTenantIdResolver(SiteSettings currentSite)
        {
            this.currentSite = currentSite;
        }

        private SiteSettings currentSite;
        public string GetTenantId()
        {
            return currentSite.Id.ToString();
        }
    }

then in startup you would simply change the registration like this:

    services.AddScoped<ITenantIdResolver, CloudscribeTenantIdResolver>();

SiteSettings will be injected into your CloudscribeTenantIdResolver allowing you to return the tenantid as a string that you can tag your data with and use to retrieve the tenant specific data. The field in your data should be indexed but it does not need to be a foreign key, this is loosley coupled data.

## Need Content?

[cloudscribe SimpleContent](https://github.com/joeaudette/cloudscribe.SimpleContent) is a simple yet flexible content and blog engine that can be used with or without cloudscribe Core. This repository includes starter kit samples with various combinations of cloudscribe components, so you can pick from either a bare bones foundation or a ready to go website with editable content.
