# DevOps Conception Class
- Student: [HIM THYA]

## Lesson 2: My CI/CD pipeline
- Project: [Flutter app + Laravel API]
- Trigger: [Push to practice branch]
- Target: [Staging + test device]

### Pipeline design
Code -> Test -> Build -> Release -> Deploy
1. Code: [Build the username/password inpur from in flutter and create the POST( /apilogin validate endpoint in Laravel)] | [Developer] | [Committed source code] | [manual]
2. Test: [Test Login with valid credentionls and invalid credentiaonls (Returens 401 error)] | [Developer] | [Test results] | [auto/manual]
3. Build: [Tag versionV v1.0 in Git and build the Flutter APK] | [Developer] | [ Tagged code + APK] | [manual]
4. Release: [Try Logging in on the device and report Usablility issuses] | [Taster/issue] | [output] | [manual]
5. Deploy: [Deploy the Laravel Login API to Staging and in install the APK on a test Phone] | [Operation/Tester] | [Running the App] | [auto]
### Controls
On test/build failure: ... | Release approval by: ...
After deployment, check: ... | If it fails: ...
Feedback for the next change: ...
Optional drawing: ![My pipeline](pipeline.png)
