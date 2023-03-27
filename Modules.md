# haski-frontend

## Table of contents

### Variables

- [i18next](../wiki/Modules#i18next)

### Components Functions

- [BreadcrumbsContainer](../wiki/Modules#breadcrumbscontainer)
- [Footer](../wiki/Modules#footer)
- [LocalNav](../wiki/Modules#localnav)
- [LoginForm](../wiki/Modules#loginform)
- [MenuBar](../wiki/Modules#menubar)

### Other Functions

- [Dashboard](../wiki/Modules#dashboard)
- [DropdownLanguage](../wiki/Modules#dropdownlanguage)
- [GraphILS](../wiki/Modules#graphils)
- [GraphListK](../wiki/Modules#graphlistk)
- [Home](../wiki/Modules#home)
- [QuestionnaireResultsModal](../wiki/Modules#questionnaireresultsmodal)
- [ResultDescriptionILS](../wiki/Modules#resultdescriptionils)
- [ResultDescriptionListK](../wiki/Modules#resultdescriptionlistk)
- [TableILS](../wiki/Modules#tableils)
- [TableListK](../wiki/Modules#tablelistk)
- [Text](../wiki/Modules#text)
- [ThemePresentation](../wiki/Modules#themepresentation)

### Pages Functions

- [App](../wiki/Modules#app)
- [Login](../wiki/Modules#login)
- [MainFrame](../wiki/Modules#mainframe)

### Shared Functions

- [logBuffer](../wiki/Modules#logbuffer)

## Variables

### i18next

• `Const` **i18next**: `i18n`

#### Defined in

node_modules/i18next/index.d.ts:1396

## Components Functions

### BreadcrumbsContainer

▸ **BreadcrumbsContainer**(): `Element`

Breadcrumbs container component.

**`Remarks`**

It contains the breadcrumbs of the application and is used in the main frame. *

#### Returns

`Element`

#### Defined in

[src/components/BreadcrumbsContainer/BreadcrumbsContainer.tsx:13](https://github.com/HASKI-Kempten/HASKI-Frontend/blob/6e05ad9/src/components/BreadcrumbsContainer/BreadcrumbsContainer.tsx#L13)

___

### Footer

▸ **Footer**(): `Element`

The footer component. *

**`Remarks`**

It contains the footer of the application and is used in the main frame.
It contains legal information and links to the imprint and privacy policy.

#### Returns

`Element`

#### Defined in

[src/components/Footer/Footer.tsx:16](https://github.com/HASKI-Kempten/HASKI-Frontend/blob/6e05ad9/src/components/Footer/Footer.tsx#L16)

___

### LocalNav

▸ **LocalNav**(): `Element`

Local navigation component for the main frame.

**`Remarks`**

It contains the topics menu as a way to navigate through the application.

#### Returns

`Element`

#### Defined in

[src/components/LocalNav/LocalNav.tsx:11](https://github.com/HASKI-Kempten/HASKI-Frontend/blob/6e05ad9/src/components/LocalNav/LocalNav.tsx#L11)

___

### LoginForm

▸ **LoginForm**(`props`): `Element`

LoginForm presents a form for the user to login.
It can be used as a standalone component on a page. The functionality
comes by default, but it can be overriden by custom functions passed as described
in LoginFormProps.useLoginForm or LoginFormProps.onSubmit and LoginFormProps.onValidate.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `props` | `LoginFormProps` | Props containing the form logic and the form state. |

#### Returns

`Element`

- The Form component.

#### Defined in

[src/components/LoginForm/LoginForm.tsx:32](https://github.com/HASKI-Kempten/HASKI-Frontend/blob/6e05ad9/src/components/LoginForm/LoginForm.tsx#L32)

___

### MenuBar

▸ **MenuBar**(): `Element`

The MenuBar component is the top bar of the application.

**`Remarks`**

It contains the logo, the user menu and the topics menu.
A search bar is planned to be added in the future.
It does not contain any logic yet, since the data is not yet available.

#### Returns

`Element`

#### Defined in

[src/components/MenuBar/MenuBar.tsx:31](https://github.com/HASKI-Kempten/HASKI-Frontend/blob/6e05ad9/src/components/MenuBar/MenuBar.tsx#L31)

___

## Other Functions

### Dashboard

▸ **Dashboard**(): `Element`

#### Returns

`Element`

#### Defined in

[src/pages/Dashboard/Dashboard.tsx:6](https://github.com/HASKI-Kempten/HASKI-Frontend/blob/6e05ad9/src/pages/Dashboard/Dashboard.tsx#L6)

___

### DropdownLanguage

▸ **DropdownLanguage**(): `Element`

DropdownLanguage is a dropdown menu that allows the user to change the language of the application.

**`Remarks`**

The language is stored in the local storage and is used to set the language of the application.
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
| Language: German | Language: English |
|--|--|
| <img src="https://user-images.githubusercontent.com/92084464/207361066-d8aafa32-7506-4fdd-9242-f2356a4f6d0c.png" width="150"/> | <img src="https://user-images.githubusercontent.com/92084464/207364081-736c6f37-db9a-4db5-9ca7-5432788e072e.png" width="150"/> |
If a component uses i18n or useTranslation(), then i18n must be mocked in the corresponding Jest test. The mock is placed above the describe statement.
```ts
jest.mock('react-i18next', () => ({
   useTranslation: () => ({t: (key:string) => key})
}));
```

#### Returns

`Element`

- The DropdownLanguage component.

#### Defined in

[src/components/DropdownLanguage/DropdownLanguage.tsx:39](https://github.com/HASKI-Kempten/HASKI-Frontend/blob/6e05ad9/src/components/DropdownLanguage/DropdownLanguage.tsx#L39)

___

### GraphILS

▸ **GraphILS**(): `Element`

#### Returns

`Element`

#### Defined in

[src/components/Questionnaire/GraphILS.tsx:34](https://github.com/HASKI-Kempten/HASKI-Frontend/blob/6e05ad9/src/components/Questionnaire/GraphILS.tsx#L34)

___

### GraphListK

▸ **GraphListK**(): `Element`

#### Returns

`Element`

#### Defined in

[src/components/Questionnaire/GraphListK.tsx:256](https://github.com/HASKI-Kempten/HASKI-Frontend/blob/6e05ad9/src/components/Questionnaire/GraphListK.tsx#L256)

___

### Home

▸ **Home**(): `Element`

#### Returns

`Element`

#### Defined in

[src/pages/Home/Home.tsx:8](https://github.com/HASKI-Kempten/HASKI-Frontend/blob/6e05ad9/src/pages/Home/Home.tsx#L8)

___

### QuestionnaireResultsModal

▸ **QuestionnaireResultsModal**(`«destructured»`): `Element`

#### Parameters

| Name | Type |
| :------ | :------ |
| `«destructured»` | `QuestionnaireResultsModalProps` |

#### Returns

`Element`

#### Defined in

[src/components/Questionnaire/QuestionnaireResultsModal.tsx:46](https://github.com/HASKI-Kempten/HASKI-Frontend/blob/6e05ad9/src/components/Questionnaire/QuestionnaireResultsModal.tsx#L46)

___

### ResultDescriptionILS

▸ **ResultDescriptionILS**(`«destructured»`): `Element`

#### Parameters

| Name | Type |
| :------ | :------ |
| `«destructured»` | `ResultDescriptionILSProps` |

#### Returns

`Element`

#### Defined in

[src/components/Questionnaire/ResultDescriptionILS.tsx:9](https://github.com/HASKI-Kempten/HASKI-Frontend/blob/6e05ad9/src/components/Questionnaire/ResultDescriptionILS.tsx#L9)

___

### ResultDescriptionListK

▸ **ResultDescriptionListK**(): `Element`

#### Returns

`Element`

#### Defined in

[src/components/Questionnaire/ResultDescriptionListK.tsx:185](https://github.com/HASKI-Kempten/HASKI-Frontend/blob/6e05ad9/src/components/Questionnaire/ResultDescriptionListK.tsx#L185)

___

### TableILS

▸ **TableILS**(): `Element`

#### Returns

`Element`

#### Defined in

[src/components/Questionnaire/TableILS.tsx:140](https://github.com/HASKI-Kempten/HASKI-Frontend/blob/6e05ad9/src/components/Questionnaire/TableILS.tsx#L140)

___

### TableListK

▸ **TableListK**(): `Element`

#### Returns

`Element`

#### Defined in

[src/components/Questionnaire/TableListK.tsx:73](https://github.com/HASKI-Kempten/HASKI-Frontend/blob/6e05ad9/src/components/Questionnaire/TableListK.tsx#L73)

___

### Text

▸ **Text**(): `Element`

#### Returns

`Element`

#### Defined in

[src/components/Text/Text.tsx:3](https://github.com/HASKI-Kempten/HASKI-Frontend/blob/6e05ad9/src/components/Text/Text.tsx#L3)

___

### ThemePresentation

▸ **ThemePresentation**(): `Element`

#### Returns

`Element`

#### Defined in

[src/pages/ThemePresentation/ThemePresentation.tsx:46](https://github.com/HASKI-Kempten/HASKI-Frontend/blob/6e05ad9/src/pages/ThemePresentation/ThemePresentation.tsx#L46)

___

## Pages Functions

### App

▸ **App**(): `Element`

App component.

**`Remarks`**

This is the main component of the application and the entry point after the index.tsx.
It contains the main frame and the routes to the other pages.
The Theme is injected here. Additionally, the AuthProvider is used to provide the authentication context.

#### Returns

`Element`

#### Defined in

[src/pages/App/App.tsx:20](https://github.com/HASKI-Kempten/HASKI-Frontend/blob/6e05ad9/src/pages/App/App.tsx#L20)

___

### Login

▸ **Login**(`props`): `Element`

Login presents a login page. It uses the LoginForm component to present the form.

**`Remarks`**

The nonce is passed by the LTI provider and is used to authenticate the user.
If the user is already authenticated, the page redirects to the home page.
This is done in the useLogin hook.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `props` | `LoginProps` | Props containing the login logic. |

#### Returns

`Element`

- The Login component.

#### Defined in

[src/pages/Login/Login.tsx:30](https://github.com/HASKI-Kempten/HASKI-Frontend/blob/6e05ad9/src/pages/Login/Login.tsx#L30)

___

### MainFrame

▸ **MainFrame**(): `Element`

Main frame component.

**`Remarks`**

It contains the main frame of the application and is used in the App.tsx.
It contains the menu bar, the breadcrumbs, the local navigation and the outlet for the other pages.
The footer is also included.
It holds a layout for all pages.
Help, Global settings and User settings are also included in the menu bar.

#### Returns

`Element`

#### Defined in

[src/pages/MainFrame/MainFrame.tsx:18](https://github.com/HASKI-Kempten/HASKI-Frontend/blob/6e05ad9/src/pages/MainFrame/MainFrame.tsx#L18)

___

## Shared Functions

### logBuffer

▸ **logBuffer**(): `void`

This function is used to log all the messages in the console and also store them in a ring buffer.

#### Returns

`void`

#### Defined in

[src/shared/logBuffer.config.ts:8](https://github.com/HASKI-Kempten/HASKI-Frontend/blob/6e05ad9/src/shared/logBuffer.config.ts#L8)
