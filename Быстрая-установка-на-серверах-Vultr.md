<div dir="rtl">

<a href="https://github.com/Xen-neX/Hiddify-Manager/wiki/All-tutorials-and-videos"><img width="100" src="https://github.com/hiddify/hiddify-config/assets/125398461/8ac5b906-105c-4b98-acf5-0e12e39e33f6" /></a>
</div>

# Быстрая установка на серверах Vultr


Полное обучающее видео по установке

В видео ниже подробно описаны все шаги, включая установку прокси, настройку доменов и поддоменов. Это видео на фарси,но если вы будете следить за шагами, то сможете с ним справиться. Мы рассматриваем возможность создания видео на английском языке для людей, не говорящих на персидском. До тех пор вы можете посетить это или следовать инструкциям в этой статье.


Для использования сайта и сервисов Vultr, пожалуйста, используйте VPN-соединение, если вы живете в странах, где действуют санкции, иначе ваш аккаунт будет закрыт.


[![vultr](https://img.youtube.com/vi/hRRg10BURJI/maxresdefault.jpg)](https://www.youtube.com/watch?v=hRRg10BURJI)

# Proxy installation steps

1. At the operating system selection stage, be sure to select Ubuntu 22.04.

2. Copy the code below.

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

# you can see the generated link from the website by using http://yourip/ or https://yourip.sslip.io in one hour, after that, it will be disapear. 
```

3. In the server section, check the Enable Cloud-Init User-Data option and put the copied code in it. After a maximum of 10 to 15 minutes, your proxy will be active.

![Group 1](https://user-images.githubusercontent.com/79760104/221190008-239cd200-4184-4c05-82ea-ff00a47e920e.jpg)

4. Now you need to set the domain. Click on [this link](https://github.com/hiddify/hiddify-config/wiki/Guide-for-setting-up-the-domain-and-finalizing-the-installation) to complete the installation.