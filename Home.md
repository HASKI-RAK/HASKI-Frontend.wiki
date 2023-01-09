
Welcome to the HASKI-Frontend wiki!

# Internationalization
The Story with the ID #86 implemented the basic functionality to change the language between German (default) and English. The translation-json-files are located at shared/translation and are used by the internationalisation. The class uses the i18n (i + _nternationalizatio(18 letters)_ + n) library. The Language is selected via a Dropdown (LanguageDropdown) and saved to the localStorage of the browser.

### Example code: 

```ts 
import {useTranslation} from "react-i18next";
                                             
export const Text = () => {
    const {t, i18n} = useTranslation();
    return(
        <div>
            <div>
                Current Language: {i18n.language} <br/>
                {(t("previousText"))} <br/>
                {(t("nextText"))} <br/>
                {(t("spellcheckText"))} <br/>
           </div>
        </div>
    )
};
```
___
### Example code outcome:
  
| Language: German | Language: English |
|--|--|
| <img src="https://user-images.githubusercontent.com/92084464/207361066-d8aafa32-7506-4fdd-9242-f2356a4f6d0c.png" width="150"/> | <img src="https://user-images.githubusercontent.com/92084464/207364081-736c6f37-db9a-4db5-9ca7-5432788e072e.png" width="150"/> |

### Jest Tests mit UseTranslation
Falls eine Komponente i18n bzw. useTranslation() benutzt, dann muss im dazugehörigen Jest-Test i18n gemockt werden. Das Mock wird oberhalb vom describe Statement platziert.
```ts
jest.mock('react-i18next', () => ({
    useTranslation: () => ({t: (key:string) => key})
}));
```
