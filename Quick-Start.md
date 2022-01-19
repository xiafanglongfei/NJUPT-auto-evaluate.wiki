1. 进入正方教务系统（推荐使用 [Chrome](https://www.google.cn/chrome/) 浏览器），接着依次进入 教务管理系统 -> 问卷调查 -> 满意度调查，打开浏览器的“开发者工具”（快捷键为 F12，不同的浏览器打开方式可能不完全相同；Mac 用户的 Safari 浏览器默认隐藏了“开发者工具”，建议换用 Chrome）。
![](https://s2.ax1x.com/2019/05/24/VissaV.png)

2. 在弹出的窗口找到 console （控制台）的 tab，将 auto-evaluate-1-manyidudiaocha.js 中的代码复制到 console 中，敲回车运行代码。稍等几秒，所有页面的评价自动完成，但不会自动提交。如果你对哪个老师特别不满意，可以回到那个老师的页面作出你真实的评价。最后手动点击提交，这一项评价完成。

   ![](https://s2.ax1x.com/2019/05/24/VisrV0.png)

   ![](https://s2.ax1x.com/2019/05/24/Vi64N6.png)

3. 上一项评价完成后，正常情况下会自动跳到“教学评价”的页面（如果没有，从这儿进入 教务管理系统 -> 活动报名 -> 教学评价），这次使用 auto-evaluate-2-jiaoxuepingjia.js 文件中的代码进行相同的操作即可。

4. Done.

**Tip**：你可能已经注意到其中有一行代码被我注释掉了。取消这行代码的注释，那么脚本在完成所有页面的评价之后，会自动帮你点击提交按钮，真正实现一键评价。

```javascript
$('iframeautoheight').contentDocument.getElementById("Button2").click()
```