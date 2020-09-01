Azure Blobs / DI registration example ([full project](https://github.com/share-magic-team/Funcat-configuration/tree/master/FuncatConfiguration.Examples/FuncatConfiguration.Examples.AzureBlobsStorage)):

```
        public void ConfigureServices(IServiceCollection services)
        {
            var azureBlobsConnectionString = Configuration.GetConnectionString("AzureBlobsConnectionString");

            var configurationManager = ConfigurationManagerBuilder
                .Create()
                .WithConfigurationType<SomeServiceConnectionSettings>() // Register SomeServiceConnectionSettings class as configuration class
                .WithConfigurationType<AnotherServiceConnectionSettings>() // Register SomeServiceConnectionSettings class as configuration class
                .WithJsonDeserializer() // Register Json serializer (FuncatConfiguration.Deserializer.Json package) -- any deserializer registration required
                .WithAzureBlobsStorage(azureBlobsConnectionString, containerName: "testconfigs", "production") // User azure blobs as storage for configurations (FuncatConfiguration.Storage.FileSystem package) -- any storage registration required
                .BuildAsync(CancellationToken.None).Result;

            services.AddConfigurationTypes(configurationManager); // Register types in container (FuncatConfiguration.DI.MicrosoftDependencyInjection package)
            services.AddControllers();
        }
```

_WithJsonDeserializer()_ - registration of JSON deserializer extension.

_WithAzureBlobsStorage(...)_ - registration of Azure Blobs storage extension.

In this case _SomeServiceConnectionSettings_ and _AnotherServiceConnectionSettings_ are classes mapped on files in azure blobs container _testconfigs_ and directory _production_:

![](https://raw.githubusercontent.com/wiki/share-magic-team/Funcat-configuration/img/container.png)


It is possible to specify configuration cache functionality and disable DI registration of specific configuration type in _WithConfigurationType_ extension method:

```
WithConfigurationType<SomeServiceConnectionSettings>(cacheConfiguration: false, registerInServiceCollection: false) // Register SomeServiceConnectionSettings type, disable configuration cache and disable registration in DI container
```