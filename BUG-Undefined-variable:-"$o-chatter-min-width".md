1.BUG Undefined variable: "$o-chatter-min-width".`
```
`	ARNING odoo-dev odoo.addons.base.models.assetsbundle: Error: Undefined variable: "$o-chatter-min-width".`
        `on line 18064:20 of stdin, in mixin `@content``
        `from line 62:7 of e:/a_a_odoo/aaa/odoochain14/addons/web/static/lib/bootstrap/scss/mixins/_breakpoints.scss, in mixin `media-breakpoint-up``
        `from line 18059:14 of stdin`
`>>             overflow: hidden;`
```
问题主要是两个文件的
`	   - /mail_enterprise/static/src/scss/mail_enterprise.scss` 14
	   `addons/web/static/lib/bootstrap/scss/mixins/_breakpoints.scss` 62
本来应该修改下第一个文件就可以的。

一般的解决方法是卸载mail_enterprise就好了，看起来是media-breakpoint-up出来问题，导致一个width找不到定义。
```
    - /mail_enterprise/static/src/scss/mail_enterprise.scss
    - /mail_enterprise/static/src/scss/mail_enterprise_mobile.scss
    - /mail_enterprise/static/src/bugfix/bugfix.scss
    - /mail_enterprise/static/src/widgets/form_renderer/form_renderer.scss
```
说白了就是有两个文件form_renderer.scss和mail_enterprise.scss中的$o-chatter-min-width改为直接值就好了，先到这里，以后有问题再完美解决。

## 插件

https://www.jetbrains.com/help/pycharm/transpiling-sass-less-and-scss-to-css.html#ws_sass_less_scss_example_scss
