# Util - FirebaseUtils.ts
This util class provides helper functions that wrap over the Firebase client exposes the necessary functionalities like authentication (Firebase Auth), data retrieval and data modification (Firebase Cloud Firestore).

## Class FirebaseUtils
### Methods:
```typescript
static isAdminLoggedIn: () => boolean;
```
Returns whether any admin is logged in or not.

```typescript
static isUserLoggedIn: () => boolean;
```
Returns whether any user (admin or otherwise) is logged in or not.

```typescript
static getFirebaseApp: () => firebase.app.App;    
 ```
Return the instance of firebase.app.App if it already exists else, It returns a new instance.

```typescript
static initialize_auth: (callback: Function) => void;
```
Initializes the firebase auth. This includes registering a listener for auth state changes.

```typescript
static getUser: () => {"name": string, "email": string};
```
Returns the name and email id of the logged in user.

```typescript
static getPageData: (collection: string, page: string) => Promise<any>;
```
Fetches and returns the data stored in the document specified using the collection and page parameters.

```typescript
static getDocNames: (collection: string) => Promise<string[]>;
```
Queries and returns the names of all the documents present in the specified collection.

```typescript
static verifyUser: () => Promise<boolean>;
```
Verifies whether the user is an admin or not.

```typescript
static login: (callback: Function) => void;
```
Initiates the login procedure. The callback is executed if the login is successful.

```typescript
static logout: (callback: Function) => void;
```
Initiates the logout procedure. The callback is executed if the logout is successful.

```typescript
static saveChanges: (collection: string, currentPage: string, page_data: Object) => void;
```
Saves changes to the specified document.