<div dir="rtl">

[**![flag_of_Iran](https://user-images.githubusercontent.com/125398461/234186932-52f1fa82-52c6-417f-8b37-08fe9250a55f.png) &nbsp;فارسی**](https://github.com/hiddify/hiddify-config/wiki/Hetzner-%D9%86%D8%B5%D8%A8-%D8%AE%DB%8C%D9%84%DB%8C-%D8%B3%D8%B1%DB%8C%D8%B9-%D8%AF%D8%B1)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<a href="https://github.com/hiddify/hiddify-config/wiki/All-tutorials-and-videos"><img width="100" src="https://github.com/hiddify/hiddify-config/assets/125398461/8ac5b906-105c-4b98-acf5-0e12e39e33f6" /></a>
</div>

# Быстрая установка на серверах Hetzner

<!--
In the video below, all the steps are described in full detail. This video is in Farsi and if you watch the steps you can handle that. Although We are considering making some English videos for non-Persian people, till then you can visit this or follow the instructions in this article.

[![Hetzner](https://img.youtube.com/vi/vQ-NAfRXTZo/maxresdefault.jpg)](https://www.youtube.com/watch?v=vQ-NAfRXTZo)
-->

## Этапы установки
- Прежде всего, войдите в свою учетную запись Hetzner и нажмите на кнопку ADD SERVER.

<div align=center>

![206861285-58832cec-a2a3-441e-91d4-8300d16584d6](https://user-images.githubusercontent.com/125398461/228821324-f873517a-a977-4370-8d35-fb56116f579f.png)
</div>

- Теперь скопируйте следующий код:

```
#cloud-config
package_upgrade: true
packages:
  - apt-transport-https
  - ca-certificates
  - curl
  - wget
  - gnupg-agent
  - software-properties-common
  - git

runcmd:
  - cd /opt
  - bash -c "$(curl -Lfo- https://raw.githubusercontent.com/hiddify/hiddify-config/main/common/download_install.sh)"

final_message: "The system is finally up, after $UPTIME seconds"
output: { all: "| tee -a /root/cloud-init-output.log" }

# Вы можете увидеть на сайте сгенерированную ссылку http://yourip/ или https://yourip.sslip.io в течение одного часа, после чего она исчезнет. 
```

- Вставьте приведенный выше код в место, показанное на картинке, и нажмите на кнопку CREATE & BUY NOW.
<div align=center>

![206861304-656682b4-17a3-44c1-89f9-7b0d89566728](https://user-images.githubusercontent.com/125398461/228821370-f99f7091-e65c-45b5-a2da-df33c9103d06.png)
</div>
- Через 10-15 минут ваш сервер будет готов, а панель станет активной. Скопируйте свой IP в соответствии с картинкой и откройте его в браузере.

<div align=center>

![206861323-1de41700-6ce4-403a-a644-0836e2a22876](https://user-images.githubusercontent.com/125398461/228821397-4c762ea9-9215-4f6b-960f-b14d862c1e0c.png)
</div>

Не забудьте подождать не менее 10 минут.

- Теперь нам нужно установить домен. Нажмите на [эту ссылку](https://github.com/Xen-neX/Hiddify-Manager/wiki/Guide-for-setting-up-the-domain-and-finalizing-the-installation), чтобы завершить установку.

Чтобы максимально эффективно использовать эту панель, ознакомьтесь с этой [статьей](https://github.com/Xen-neX/Hiddify-Manager/wiki/How-to-configure-Hiddify-Panel-properly).