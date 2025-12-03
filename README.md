
插件地址如下：https://microsoftedge.microsoft.com/addons/detail/%E8%93%9D%E6%B9%96%E5%8A%A9%E6%89%8B/bdpnobnbmohdjlimbdgldfgijhmliokm?hl=en-GB

所用技术：
* 1、通过浏览器插件向指定url网页注入js代码(类似油猴桃插件Tampermonkey)
* 2、浏览器插件通过chrome.tabs.sendMessage控制web页面
* 3、web页面通过postMessage控制iframe页面(是不同域名,js无法直接操作)
* 4、html2canvas插件使用
* 2、python terser压缩代码插件使用

**虽然所用技术不是很复杂，但是小小插件也包含几种不同类型的技术，对于其他项目的开发具有参考意义，欢迎大家踊跃交流**
