Nuget packages:<br />
[FuncatConfiguration](https://www.nuget.org/packages/FuncatConfiguration) - base package<br />
[FuncatConfiguration.Abstractions](https://www.nuget.org/packages/FuncatConfiguration.Abstractions) - package with storage and serialization abstractions<br />
[FuncatConfiguration.Deserializer.Json](https://www.nuget.org/packages/FuncatConfiguration.Deserializer.Json) - json deserializer extension<br />
[FuncatConfiguration.DI.MicrosoftDependencyInjection](https://www.nuget.org/packages/FuncatConfiguration.DI.MicrosoftDependencyInjection) - Microsoft DI extension to register configuration types in container<br />
[FuncatConfiguration.Storage.AzureBlobs](https://www.nuget.org/packages/FuncatConfiguration.Storage.AzureBlobs) - Azure Blobs configuration storage extension<br />
[FuncatConfiguration.Storage.FileSystem](https://www.nuget.org/packages/FuncatConfiguration.Storage.FileSystem) - file system configuration storage extension<br /><br />

**Azure Blobs / DI registration example** ([full project](https://github.com/share-magic-team/Funcat-configuration/tree/master/FuncatConfiguration.Examples/FuncatConfiguration.Examples.AzureBlobsStorage)):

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

After registration in DI container configurations are available in services and controllers:

```
        public TestController(SomeServiceConnectionSettings someServiceConnectionSettings, AnotherServiceConnectionSettings anotherServiceConnectionSettings)
        {
            _someServiceConnectionSettings = someServiceConnectionSettings;
            _anotherServiceConnectionSettings = anotherServiceConnectionSettings;
        }
```

It is possible to specify configuration cache functionality and disable DI registration of specific configuration type in _WithConfigurationType_ extension method:

```
        WithConfigurationType<SomeServiceConnectionSettings>(cacheConfiguration: false, registerInServiceCollection: false) // Register SomeServiceConnectionSettings type, disable configuration cache and disable registration in DI container
```
<br /><br />
**File system / Manual configuration retrieval** ([full project](https://github.com/share-magic-team/Funcat-configuration/tree/master/FuncatConfiguration.Examples/FuncatConfiguration.Examples.FileSystemStorage))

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

In this case, configuration classes _SomeServiceConnectionSettings_ and _AnotherServiceConnectionSettings_ are mapped on files in subdirectory _ProdConfigurations_ of executables directory:

![](https://raw.githubusercontent.com/wiki/share-magic-team/Funcat-configuration/img/file.png)

It is possible to get deserialized configuration classes manually, without DI container:
```
var someServiceConfig = await configurationManager.GetConfigurationAsync<SomeServiceConnectionSettings>(CancellationToken.None);
```

**When configuration type of '*Configuration' naming format is registered without explicitly specified name, then postfix '*Configuration' is removed. In example, json file should be named 'mongoDbConnection.json' and **_not_** 'mongoDbConnectionConfiguration.json'**:

```
            var configurationManager = ConfigurationManagerBuilder
                .Create()
                .WithConfigurationType<MongoDbConnectionConfiguration>() // Register SomeServiceConnectionSettings class as configuration class
                .WithJsonDeserializer() // Register Json serializer -- any deserializer registration required
                .WithFileSystemStorage(folder: "ProdConfigurations") // User file system as storage for configurations -- any storage registration required
                .BuildAsync(CancellationToken.None).Result;

```


[How to extend](https://github.com/share-magic-team/Funcat-configuration/wiki/2-Extensibility)