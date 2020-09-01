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

In this case, _SomeServiceConnectionSettings_ and _AnotherServiceConnectionSettings_ are classes mapped on files in azure blobs container _testconfigs_ and directory _production_:

![](https://raw.githubusercontent.com/wiki/share-magic-team/Funcat-configuration/img/container.png)


It is possible to specify configuration cache functionality and disable DI registration of specific configuration type in _WithConfigurationType_ extension method:

```
WithConfigurationType<SomeServiceConnectionSettings>(cacheConfiguration: false, registerInServiceCollection: false) // Register SomeServiceConnectionSettings type, disable configuration cache and disable registration in DI container
```


File system / Manual configuration retrieval

```
            var configurationManager = ConfigurationManagerBuilder
                .Create()
                .WithConfigurationType<SomeServiceConnectionSettings>() // Register SomeServiceConnectionSettings class as configuration class
                .WithConfigurationType<AnotherServiceConnectionSettings>() // Register SomeServiceConnectionSettings class as configuration class
                .WithJsonDeserializer() // Register Json serializer -- any deserializer registration required
                .WithFileSystemStorage(folder: "ProdConfigurations") // User file system as storage for configurations -- any storage registration required
                .BuildAsync(CancellationToken.None).Result;

            // Get config explicitly
            var someServiceConfig = configurationManager.GetConfigurationAsync<SomeServiceConnectionSettings>(CancellationToken.None).Result;
```

In this case, configuration classes _SomeServiceConnectionSettings_ and _AnotherServiceConnectionSettings_ are mapped on files where executables:

![](https://raw.githubusercontent.com/wiki/share-magic-team/Funcat-configuration/img/file.png)