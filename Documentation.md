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

You need to apply for an [IBM Cloud Lite](https://www.ibm.com/cloud/lite-account) account and get your own API key of Watson Language Translator. For free plan, you can translate up to 1,000,000 characters per month.

This plugin uses the API key to query the translation engine. The API key are not used except for query!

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
![setup_06](https://user-images.githubusercontent.com/84167/43360655-b622f3b2-92f4-11e8-8af1-f1e0a47c1110.png)
1. Click **Language Translator** in the catalog.
![setup_08](https://user-images.githubusercontent.com/84167/43360660-be07b3a6-92f4-11e8-9f80-2b2da53a1407.png)
1. Select **Lite** plan, click **Create**. Note: If you want unlimited, please select other plan.
![setup_10](https://user-images.githubusercontent.com/84167/43360661-be2e2978-92f4-11e8-871b-f9f5293791f5.png)
1. Click **View** of the created service credentials. Please remember the displayed `apikey`.
![setup_15](https://user-images.githubusercontent.com/84167/43360662-be545922-92f4-11e8-9e6c-8f8452adb7f8.png)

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
1. Enter **Username**, **Password**, and select **Source language**(e.g.: When using Japanese `ja - Japanese`). Click **Save Changes**.
![usage_1](https://user-images.githubusercontent.com/84167/43360684-6172a622-92f5-11e8-8960-5e1ec98b27e0.png)
1. When you will update the post, then the post slug will be automatically translated into English. The page, category and taxonomy as well.
![usage_2](https://user-images.githubusercontent.com/84167/37238058-3b5679f8-2461-11e8-8db6-28f93830c692.png)
