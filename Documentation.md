This is a document for using WordPress plugin "Simple Slug Translate".

* [Simple Slug Translate — WordPress Plugins](https://wordpress.org/plugins/simple-slug-translate/)

## Table of Contents

* [Registering Language Translator](#registering-language-translator)
  * [About Language Translator](#about-language-translator)
  * [Registration](#registration)
* [Installation](#installation)
  * [Installation Instructions](#installation-instructions)
  * [Usage](#usage)

## Registering Language Translator

### About Language Translator

Simple Slug Translate can translate the post, page, category and taxonomy slugs to English automatically.

The translation engine is powered by [Watson Language Translator](https://www.ibm.com/watson/services/language-translator/).

You need to apply for an [IBM Cloud Lite](https://www.ibm.com/cloud/lite-account) account and get your own username and password of Watson Language Translator. For free plan, you can translate up to 1,000,000 characters per month.

This plugin uses the username and password to query the translation engine. The username and password are not used except for query!

### Registration

1. Unless you already have one, go ahead and create a free IBM Cloud Lite account. Open a web browser, and visit [https://console.bluemix.net/registration/free](https://console.bluemix.net/registration/free).
![setup_01](https://user-images.githubusercontent.com/84167/37237284-cc8d46f2-2454-11e8-8bfd-b905e67c09f4.png)
1. Enter your profiles and click **Create Account**.
![setup_02](https://user-images.githubusercontent.com/84167/37237285-ccb16348-2454-11e8-9a99-bc37d514b87c.png)
1. Temporary registration is completed. To complete your registration, check your email.
![setup_03](https://user-images.githubusercontent.com/84167/37237286-ccd8abe2-2454-11e8-91b0-1f9af3c36273.png)
1. Click the confirmation link in your email, and your account will be activated. Click **Log in**.
![setup_04](https://user-images.githubusercontent.com/84167/37237287-ccfecdea-2454-11e8-93a7-96a0c6032633.png)
1. Enter your email address and password and login.
![setup_05](https://user-images.githubusercontent.com/84167/37237288-cd2b6d8c-2454-11e8-9da8-0462b4605531.png)
1. Click **Catalog**.
![setup_06](https://user-images.githubusercontent.com/84167/37237845-1d9d589a-245d-11e8-97de-e55af2c20bd7.png)
1. Click **Watson**.
![setup_07](https://user-images.githubusercontent.com/84167/37237290-cd76ded4-2454-11e8-8321-841b48324863.png)
1. Click **Language Translator**.
![setup_08](https://user-images.githubusercontent.com/84167/37237291-cd9ed1be-2454-11e8-802b-0dca346ed672.png)
1. Select **Lite** plan, click **Create**. Note: If you want unlimited, please select other plan.
![setup_10](https://user-images.githubusercontent.com/84167/37237293-ce3c0916-2454-11e8-8c40-11e5114f1e28.png)
1. Click **Service credentials**.
![setup_11](https://user-images.githubusercontent.com/84167/37237294-ce7bd74e-2454-11e8-8acd-ad8ce4a6e67f.png)
1. Click **New credential**.
![setup_12](https://user-images.githubusercontent.com/84167/37237295-cea34522-2454-11e8-8de4-2fcd71b6a933.png)
1. Enter your credential name. For example: `simple_slug_translate`. Click **Add**.
![setup_13](https://user-images.githubusercontent.com/84167/37237296-cecc901c-2454-11e8-8382-fd3ab4b5477f.png)
1. Click **View credentials**.
![setup_14](https://user-images.githubusercontent.com/84167/37237297-cef3dbcc-2454-11e8-96ec-5c3da979a36e.png)
1. Please remember the displayed `username` and `password`.
![setup_15](https://user-images.githubusercontent.com/84167/37237298-cf185aba-2454-11e8-8467-5ba898b75900.png)

## Installation

### Installation Instructions

You can install Simple Slug Translate directly from the WordPress admin panel.

1. Navigate to the **Plugins** -> **Add New** and search for "Simple Slug Translate"
1. Click **Install Now**
1. Click **Activate**

You can also install manually.

1. Upload the simple-slug-translate directory to the plugins directory.
1. Activate the plugin through the **Plugins** menu in WordPress.

### Usage

1. Navigate to the **Settings** -> **Simple Slug Translate**.
1. Enter **Username**, **Password**, and select **Source language**. Click **Save Changes**.
![usage_1](https://user-images.githubusercontent.com/84167/37238057-3b31a164-2461-11e8-8eeb-6909f734c182.png)
1. When you will update the post, then the post slug will be automatically translated into English. The page, category and taxonomy as well.
![usage_2](https://user-images.githubusercontent.com/84167/37238058-3b5679f8-2461-11e8-8db6-28f93830c692.png)
