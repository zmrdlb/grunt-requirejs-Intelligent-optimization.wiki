# 安装优化所需的grunt插件
已经完成了grunt的安装，则进入tools里，根据里面的package.json里面列出的插件列表，执行npm install安装插件
# requirejs优化配置
打开Gruntfile.js。优化配置在此文件中，并给出了详细的说明
## requirejs优化自定义配置
自定义配置在变量requirejsconfig里，下面列出简单介绍，具体更详细的使用和介绍请在Gruntfile.js中查看：

1. mfolder: 需要优化的js代码所处的文件夹。web工程目录里默认建立一个存放所有需要优化的js的文件夹，如page；

2. modules: 默认优化文件配置项，即[requirejs官方优化配置项说明build.js](https://github.com/jrburke/r.js/blob/master/build/example.build.js)里的modules。更多优化说明请参见[requirejs优化官方文档](http://www.requirejs.cn/docs/optimization.html)

3. exclude: 给每个待打包的文件，指定不需要打包的文件。说明如下：
   `{name: ['file']} 打包name文件或文件夹下的所有文件，排除对指定file列表的文件的打包
	* 配置情况举例说明如下：
	* {
	    'all': ['api1'] 所有的modules和mfolder中配置的需要打包的文件，不打包模块依赖api1

	    'page': ['api1'] page文件夹下的所有文件都不打包模块依赖api1
		
	    'page/main1': ['api1'] page/main1.js不打包模块依赖api1
	* }
	* 不需要此项，则为{}`
***

## requirejs优化基本配置
在Gruntfile.js里面可看到如下代码：可参见[build.js](https://github.com/jrburke/r.js/blob/master/build/example.build.js)

`options: {

   appDir: "../web/js", //将js下的代码全部压缩复制到dir参数指定的目录中

   baseUrl: ".", //相对于appDir的baseUrl设置

   dir: "../build/js", //目标文件夹

   keepBuildDir: false, //设置为false,则会先清空dir里面的文件

   //配置文件config.js中相关路径的配置项

   paths: {
	'api1': 'third/api1',
	'api2': 'third/api2',
        'jquery': 'http://www.zmr.com/lib/js/core/jquery/jquery-1.11.3.min'
   },

   //需要打包（优化）的文件

   modules: requirejsconfig.modules
}`

***
# 执行优化操作
定位到tools文件夹里，在node环境中执行命令grunt.

提示without error,则可在build/js文件夹中查看优化后的代码。