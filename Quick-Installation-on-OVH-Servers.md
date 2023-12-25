<div dir="rtl">

<a href="https://github.com/hiddify/hiddify-config/wiki/All-tutorials-and-videos"><img width="100" src="https://github.com/hiddify/hiddify-config/assets/125398461/8ac5b906-105c-4b98-acf5-0e12e39e33f6" /></a>
</div>


# Быстрая установка на серверах OVH

В видео ниже описаны все шаги. то видео на фарси, но если вы будете следить за шагами, то сможете разобраться. Хотя мы рассматриваем возможность создания видео на других языках, до тех пор вы можете смотреть на фарси или следовать инструкциям в данной статье.

[![OVH](https://img.youtube.com/vi/06fMizOb-DE/maxresdefault.jpg)](https://www.youtube.com/watch?v=06fMizOb-DE)

# Этапы установки
1. Скопируйте приведенный ниже код:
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

* Не забудьте подождать хотя бы 10 минут.

* Теперь нам нужно установить домен. Нажмите на [эту ссылку](https://github.com/Xen-neX/Hiddify-Manager/wiki/Guide-for-setting-up-the-domain-and-finalizing-the-installation), чтобы завершить установку.

* Чтобы максимально эффективно использовать эту панель, ознакомьтесь с этой [статьей](https://github.com/Xen-neX/Hiddify-Manager/wiki/How-to-configure-Hiddify-Panel-properly).