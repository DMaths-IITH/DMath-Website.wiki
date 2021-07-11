# Util - DeployUtils.ts
This util exposes a function that can be used to trigger the github actions build and deploy procedure. It is called once all the necessary changes are done, so that a new set of static files can be generated and deployed on to the server.

## Function deploy
```typescript
function deploy(token: string): Promise<void>
```
Triggers the 'Build and Deploy' github action workflow. The token is a secure access token that has to be supplied by the admin before triggering the build. 