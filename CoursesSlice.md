# Interface: CoursesSlice

## Table of contents

### Properties

- [\_cache\_courses](../wiki/CoursesSlice#_cache_courses)
- [fetchCourses](../wiki/CoursesSlice#fetchcourses)

## Properties

### \_cache\_courses

• **\_cache\_courses**: [`Course`](../wiki/Exports#course)[]

#### Defined in

[src/common/store/Slices/CoursesSlice.ts:7](https://github.com/HASKI-RAK/HASKI-Frontend/blob/7bb0abe/src/common/store/Slices/CoursesSlice.ts#L7)

___

### fetchCourses

• **fetchCourses**: (`userId`: `number`, `lmsUserId`: `number`, `studentId`: `number`) => `Promise`<[`Course`](../wiki/Exports#course)[]\>

#### Type declaration

▸ (`userId`, `lmsUserId`, `studentId`): `Promise`<[`Course`](../wiki/Exports#course)[]\>

##### Parameters

| Name | Type |
| :------ | :------ |
| `userId` | `number` |
| `lmsUserId` | `number` |
| `studentId` | `number` |

##### Returns

`Promise`<[`Course`](../wiki/Exports#course)[]\>

#### Defined in

[src/common/store/Slices/CoursesSlice.ts:8](https://github.com/HASKI-RAK/HASKI-Frontend/blob/7bb0abe/src/common/store/Slices/CoursesSlice.ts#L8)
