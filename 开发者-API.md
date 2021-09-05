# Maven 仓库
Repositories:

    <repository>
      <id>md_5-snapshots</id>
      <url>https://repo.md-5.net/content/repositories/snapshots/</url>
    </repository>
    <repository>
      <id>md_5-releases</id>
      <url>https://repo.md-5.net/content/repositories/releases/</url>
    </repository>


依赖 NoCheatPlus:

    <dependency>
      <groupId>fr.neatmonster</groupId>
      <artifactId>nocheatplus</artifactId>
      <version>3.16.1-SNAPSHOT</version>
      <scope>provided</scope>
    </dependency>

# 插件API
可以通过: `NCPAPIProvider.getNocheatPlusAPI()` 方法来获取NCPAPI

但是这个API只包含少量方法，但是足够用，如果你需要更多，请注册 IGenericInstanceRegistry Handle