Registration example:

```
        public void ConfigureServices(IServiceCollection services)
        {
            var azureBlobsConnectionString = Configuration.GetConnectionString("AzureBlobsConnectionString");

            var configurationManager = ConfigurationManagerBuilder
                .Create()
                .WithConfigurationType<**SomeServiceConnectionSettings**>() // Register SomeServiceConnectionSettings class as configuration class
                .WithConfigurationType<**AnotherServiceConnectionSettings**>() // Register SomeServiceConnectionSettings class as configuration class
                .WithJsonDeserializer() // Register Json serializer (FuncatConfiguration.Deserializer.Json package) -- any deserializer registration required
                .WithAzureBlobsStorage(azureBlobsConnectionString, containerName: "testconfigs", "production") // User azure blobs as storage for configurations (FuncatConfiguration.Storage.FileSystem package) -- any storage registration required
                .BuildAsync(CancellationToken.None).Result;

            services.AddConfigurationTypes(configurationManager); // Register types in container (FuncatConfiguration.DI.MicrosoftDependencyInjection package)
            services.AddControllers();
        }
```

In this case _SomeServiceConnectionSettings_ and _AnotherServiceConnectionSettings_ classes are mapped on files in azure blobs container _testconfigs_ and directory _production_.



![](https://raw.githubusercontent.com/wiki/share-magic-team/Funcat-configuration/img/container.png)