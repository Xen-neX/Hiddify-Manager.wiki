<div dir="rtl">

<a href="https://github.com/Xen-neX/Hiddify-Manager/wiki/All-tutorials-and-videos"><img width="100" src="https://github.com/hiddify/hiddify-config/assets/125398461/8ac5b906-105c-4b98-acf5-0e12e39e33f6" /></a>
</div>

# Быстрая установка на серверах Vultr


Полное обучающее видео по установке

В видео ниже подробно описаны все шаги, включая установку прокси, настройку доменов и поддоменов. Это видео на фарси, но если вы будете следить за шагами, то сможете с ним справиться. Мы рассматриваем возможность создания видео на других языках для людей, не говорящих на персидском. Но пока что вы можете смотреть видео на фарси или следовать инструкциям в этой статье.


Для использования сайта и сервисов Vultr, пожалуйста, используйте VPN-соединение, если вы живете в странах, где действуют санкции, иначе ваш аккаунт будет закрыт.


[![vultr](https://img.youtube.com/vi/hRRg10BURJI/maxresdefault.jpg)](https://www.youtube.com/watch?v=hRRg10BURJI)

# Этапы установки

1. На этапе выбора операционной системы обязательно выберите Ubuntu 22.04.

2. Скопируйте приведенный ниже код.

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

# Вы сможете увидеть на сайте сгенерированную ссылку типа http://yourip/ или https://yourip.sslip.io в течение одного часа, после чего она исчезнет. 
```

3.  В разделе "Сервер" отметьте опцию Enable Cloud-Init User-Data и поместите в нее скопированный код. Спустя максимум 10-15 минут ваш прокси будет активен.

![Group 1](https://user-images.githubusercontent.com/79760104/221190008-239cd200-4184-4c05-82ea-ff00a47e920e.jpg)

4. Теперь нам нужно установить домен. Нажмите на [эту ссылку](https://github.com/Xen-neX/Hiddify-Manager/wiki/Guide-for-setting-up-the-domain-and-finalizing-the-installation), чтобы завершить установку.

Чтобы максимально эффективно использовать эту панель, ознакомьтесь с этой [статьей](https://github.com/Xen-neX/Hiddify-Manager/wiki/How-to-configure-Hiddify-Panel-properly).