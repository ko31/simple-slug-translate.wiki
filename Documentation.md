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

1. Unless you already have one, go ahead and create a free IBM Cloud Lite account. Open a web browser, and visit [https://cloud.ibm.com/registration](https://cloud.ibm.com/registration).
![setup_01](https://user-images.githubusercontent.com/84167/57338149-4c77ca80-7167-11e9-9e00-17bf0cbf91cb.png)
1. Enter your profiles and click **Create Account**.
![setup_02](https://user-images.githubusercontent.com/84167/57338150-4d106100-7167-11e9-86db-a9e285ef4cad.png)
1. Temporary registration is completed. To complete your registration, check your email.
![setup_03](https://user-images.githubusercontent.com/84167/37237286-ccd8abe2-2454-11e8-91b0-1f9af3c36273.png)
1. Click the confirmation link in your email, and your account will be activated. Click **Log in**.
![setup_04](https://user-images.githubusercontent.com/84167/57338151-4d106100-7167-11e9-8746-0fc6e34a1c50.png)
1. Enter your email address and password and login. Note: You will be automatically logged in as soon as your account registration is complete.
![setup_05](https://user-images.githubusercontent.com/84167/37237288-cd2b6d8c-2454-11e8-9da8-0462b4605531.png)
1. Click **Catalog**.
![setup_06](https://user-images.githubusercontent.com/84167/57338152-4d106100-7167-11e9-99d2-efc238951cb9.png)
1. Click **Language Translator** in the catalog.
![setup_08](https://user-images.githubusercontent.com/84167/57338154-4d106100-7167-11e9-9b26-cbb5a317a8b2.png)
1. Choose a location **Dallas** (other than Dallas), select **Lite** plan, click **Create**. Note: If you want unlimited, please select other plan.
![setup_09](https://user-images.githubusercontent.com/84167/57338155-4da8f780-7167-11e9-91c6-34e915b149e9.png)
![setup_10](https://user-images.githubusercontent.com/84167/43360661-be2e2978-92f4-11e8-871b-f9f5293791f5.png)
1. Click **Manage**.
![setup_11](https://user-images.githubusercontent.com/84167/57338156-4da8f780-7167-11e9-9105-256449040996.png)
1. Make a note of the value by clicking the Copy `API Key` and `URL` button for the credential. Used for plug-in settings described later.
![setup_15](https://user-images.githubusercontent.com/84167/57338157-4da8f780-7167-11e9-90cd-774b418a79f9.png)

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
1. Enter the **API key**, **Endpoint URL** (obtained at the time of previous registration), and select **Source language**(e.g.: When using Japanese `ja - Japanese`). Click **Save Changes**.
![usage_1](https://user-images.githubusercontent.com/84167/57338500-8e554080-7168-11e9-8b5f-4bcc57cb3bc6.png)
1. The settings are correct if the following message appears on the screen after saving. If you get an error message, please check the setting value of **API Key** and **Endpoint URL**.
![usage_1](https://user-images.githubusercontent.com/84167/57338592-e8ee9c80-7168-11e9-9159-1c4fb48a1c84.png)
1. When you will update the post, then the post slug will be automatically translated into English. The page, category and taxonomy as well.
![usage_2](https://user-images.githubusercontent.com/84167/37238058-3b5679f8-2461-11e8-8db6-28f93830c692.png)
