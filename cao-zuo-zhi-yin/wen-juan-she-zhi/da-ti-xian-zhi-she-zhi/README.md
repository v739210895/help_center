# 作答设置

## 每个用户ID只能回答一次

<figure><img src="../../../.gitbook/assets/image (1462).png" alt=""><figcaption></figcaption></figure>

此功能需要配合微信、QQ登录验证或MSDK登录验证使用。功能启用后，根据用户ID判断该用户是否已答题，若已答题，不可打开问卷。重复答题提示语按所设置的答卷语言显示翻译。

![重复答题提示](<../../../.gitbook/assets/image (48).png>)



## 每个浏览器只能答一次

功能启用后，根据用户当前的浏览器标识判断该用户是否已答题，若该用户已答题，会禁止打开问卷。

<figure><img src="../../../.gitbook/assets/image (1463).png" alt=""><figcaption></figcaption></figure>

{% hint style="info" %}
若用户清理浏览器缓存后，可再次回答问卷。
{% endhint %}

## 白名单答题限制

<figure><img src="../../../.gitbook/assets/image (1464).png" alt=""><figcaption></figcaption></figure>

功能启用后，打开问卷时会先校验当前答题者是否白名单用户，白名单用户才能访问问卷。

<figure><img src="../../../.gitbook/assets/image (1436).png" alt=""><figcaption></figcaption></figure>

{% hint style="info" %}
白名单文件大小限制**10MB**；白名单用户数量不限，可参考：

【openid】（22位）：可上传约30万个

【QQ号】（9位）：可上传约75万个

【手机号】（11位）：可上传约60万个
{% endhint %}

### 白名单文件规则说明

#### QQ号/手机号

直接写入白名单用户的QQ号/手机号，每行一个号码。

#### openid

直接写入白名单用户的openid，每行一个号码，需配合以下任一登录功能使用。

| 登录验证方式      | openid值说明                                                                                                                                                                                                                  | 示例值                                                                                       |
| ----------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- |
| 微信、QQ登录验证   | 用户通过微信/QQ登录问卷后的openid（非游戏openid），QQ号转openid方法请参考[QQ号转openid](https://imur.gitbook.io/help_center/chang-jian-wen-ti/uidopenid-zhuan-huan-qq-hao#fu-lu-openid-shi-shen-me-ying-yong-nei-yong-hu-shen-fen-de-wei-yi-biao-shi) | <p>【QQ】78F2938728791F866806043CEFF5222D</p><p>【微信】</p><p>oY2--whSvI7JPzmQWcRg7o60TpdQ</p> |
| MSDK登录验证：v3 | 游戏内的玩家openid                                                                                                                                                                                                               | 56C589029A4C0BD2282D5CD2DD5725F2                                                          |
| MSDK登录验证：v5 | 游戏内的玩家gopenid                                                                                                                                                                                                              | 13293484783071200846                                                                      |
| 参数传递（严格校验）  | <p>参数传递时的uid值（由游戏自定义），</p><p>详情可参考<a href="../../../api-wen-dang/cai-ji-wan-jia-openid/fei-msdk-deng-lu-tai-chuan-di-jie-kou.md">参数传递接口（严格校验模式）</a></p>                                                                    | 30291658356950347                                                                         |
| 参数传递（不校验）   | 参数传递时的openid值（由游戏自定义），详情可参考[参数传递接口（不校验模式）](../../../api-wen-dang/cai-ji-wan-jia-openid/can-shu-chuan-di-jie-kou-bu-xiao-yan-mo-shi.md)                                                                                     | 30291658356950347                                                                         |

## 自定义问卷开始/结束时间

开启后可设定问卷开始和结束时间，注意：定时计划将在您发布问卷且审核通过后自动激活，请记得先手动发布问卷

<figure><img src="../../../.gitbook/assets/image (1465).png" alt=""><figcaption></figcaption></figure>

## 提交问卷后跳转至结束页

设置提交问卷后跳转到某个指定的url页面

<figure><img src="../../../.gitbook/assets/image (1466).png" alt=""><figcaption></figcaption></figure>
