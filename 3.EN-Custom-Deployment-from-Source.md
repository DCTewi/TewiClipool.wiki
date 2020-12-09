## Custom Deployment from Source

First of all, you need to clone the repo.

### Custom Site Name

Edit  `<title>` tag in `Client/wwwroot/index.html`

Edit `name` and `short_name` in `Client/wwwroot/manfest.json`

Edit `LocalStrings.Navagation.SiteName` in `Shared/Models/LocalStrings.cs`

### Custom Background Picture of Sidebar

Change the `Client/wwwroot/sidebar.png` with your picture. Remember to configure its opacity to 50% ~ 60%.

### Custom Literal Strings

`Shared/Models/LocalStrings.cs`

### Publish Solution

```shell
dotnet publish -c Release -o publish/TewiClipool/app/
dotnet tool install --global dotnet-ef
cd Server
dotnet ef database update
mv TewiClipool.db ../publish/TewiClipool/
```

then you can [Quick Deployment from Release](https://github.com/DCTewi/TewiClipool/wiki/Quick-Deployment-from-Release)