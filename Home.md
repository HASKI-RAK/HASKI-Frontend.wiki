Welcome to the HASKI-Frontend wiki!

# Internationalization
The Story with the ID #86 implemented the basic functionality to change the language between German (default) and English. The translation-json-files are located at shared/translation and are used by the internationalisation. The class uses the i18n (i + _nternationalizatio(18 letters)_ + n) library.

|Example code how to use:| Example image: |
|------------------------|----------------|
|```ts|
|import {useTranslation} from "react-i18next";|
|                                             |
|export const Text = () => {|
|    const {t, i18n} = useTranslation();|
|    return(|
|        <div>|
|            <div>|
|                Current Language: {i18n.language} <br/>|
|                {(t("previousText"))} <br/>|
|                {(t("nextText"))} <br/>|
|                {(t("spellcheckText"))} <br/>|
|            </div>|
|        </div>|
|    )|
|};|
|```| 

Example code run image:
![image](https://user-images.githubusercontent.com/92084464/207361066-d8aafa32-7506-4fdd-9242-f2356a4f6d0c.png)
