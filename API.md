How to check Watson Language Translator API, Try the following command in the console.

`curl --user apikey:[Your API Key] --request POST --header "Content-Type: application/json" --data '{"text":"こんにちは","source":"ja","target":"en"}' "https://gateway.watsonplatform.net/language-translator/api/v3/translate?version=2018-05-01"`