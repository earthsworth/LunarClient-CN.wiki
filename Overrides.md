## 官方对Overrides的解释

您也有权用您自己的版本覆盖我们版本的某些第三方模组。这可以通过将修改后的jar文件放入%USER_PROFILE%/.lunarclient/offline/multiver/overrides/来完成。您也可以通过单击登月客户端启动器“关于”选项卡中的“覆盖”按钮来访问此目录。

修改后的 jar 文件的名称必须与要覆盖的文件相同。例如，要在 Minecraft 1.8 上覆盖 ReplayMod，您的 jar 文件必须命名为ReplayMod_v1_8.jar。月球客户端不扫描此文件夹;只会加载完全匹配。Lunar Client 使用的所有 jar 文件都可以在 ~/.lunarclient/offline/multiver/ 中找到。可以覆盖的 jar 文件遵循<Mod Name>_<Version>.jar格式。jar 名称的更多示例：Forge_v1_8.jar、ReplayMod_v1_8.jar等。

未放置在覆盖文件夹中而是直接放置在多路器文件夹中的 jar 文件将被启动器覆盖。必须将 jar 文件放置在要加载的覆盖文件夹中。我们选择了这种方法，而不是单个模组/文件夹，因为我们的启动过程涉及对所有必需的文件进行哈希处理，并在它们的 SHA1 校验和与我们预期不匹配时替换它们。

请注意，我们无法保证以这种方式加载的任何替代 mod 文件的兼容性，尽管在使用此功能时不会故意禁用任何功能。

## 人话

> 来自[issues#8](https://github.com/CubeWhy/LunarClient-CN/issues/8)

在美丽的 %USER_PROFILE%/.lunarclient/offline/multiver/overrides/ 目录下，可以放自己的 Mod。

理论上应该要在版本里选 Forge 选项，但是说了可以加 Forge_v1_8.jar 是不是意味着可以手动给某些版本安装 Forge？

放进去的 Mod 格式应该是：Mod 名称+_+v1_+Minecraft 版本号+.jar，像是 ReplayMod_v1_8.jar 就是一个很好的例子
