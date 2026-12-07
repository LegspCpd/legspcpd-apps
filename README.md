# LegspCpd Apps

LegspCpd Apps 的静态说明站点：首页、隐私政策、服务条款，中英文各一份。

站点根目录提供 `window.LegspCpdConsent`，用来读取和设置访客的 Cookie 选择。选择结果存在 `localStorage` 的 `legspcpd_cookie_choice`，有效期 180 天。

```js
// 当前选择：'necessary' 或 'analytics'（没选过时返回 'necessary'）
var level = window.LegspCpdConsent.get();

// 是否已经选过
if (window.LegspCpdConsent.decided()) { /* ... */ }

// 只有用户允许匿名统计时才加载统计脚本
if (window.LegspCpdConsent.get() === 'analytics') {
  // 在这里插入 GA4 / Clarity / Metrica / Meta Pixel / Umami / Cloudflare Web Analytics
}

// 用户重新选择时触发，detail.level 是新的选择
window.addEventListener('legspcpd:consent', function (e) {
  console.log(e.detail.level);
});

// 打开底部偏好条，让用户重新选
window.LegspCpdConsent.open();

// 代码里直接写入选择（一般不需要）
window.LegspCpdConsent.set('analytics');
```

统计脚本不要写在页面头部。等 `DOMContentLoaded` 之后读一次选择，再决定加载不加载。
