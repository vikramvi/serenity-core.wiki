## **File Upload**

### Invalid

- curl -u serenitylabs:129f4d2a-4626-4aca-825d-7eb9a0308a47 -X POST -H "Content-Type: application/octet-stream" https://saucelabs.com/rest/v1/storage/serenitylabs/WordPress.zip?overwrite=true --data-binary @/src/test/java/integration/resources/WordPress.zip

`Warning: Couldn't read data from file`
`Warning: "/src/test/java/integration/resourc/WordPress-debug.apk", this makes`
`Warning: an empty POST.`
`{"username": "serenitylabs", "size": 0, "md5": "d41d8cd98f00b204e9800998ecf8427e", "filename": "WordPress-debug.apk"}`

### Valid

- Goto file ( to be uploaded ) directory

- curl -u serenitylabs:129f4d2a-4626-4aca-825d-7eb9a0308a47 -X POST -H "Content-Type: application/octet-stream" https://saucelabs.com/rest/v1/storage/serenitylabs/WordPress.zip?overwrite=true --data-binary @WordPress.zip


- curl -u serenitylabs:129f4d2a-4626-4aca-825d-7eb9a0308a47 -X POST -H "Content-Type: application/octet-stream" https://saucelabs.com/rest/v1/storage/serenitylabs/WordPress-debug.apk?overwrite=true --data-binary @WordPress-debug.apk


## Command Line Execution

- mvn surefire:test -Dtest=WordPressAppTest -Dsaucelabs.url=http://serenitylabs:129f4d2a-4626-4aca-825d-7eb9a0308a47@ondemand.saucelabs.com:80/wd/hub -Dsaucelabs.access.key=129f4d2a-4626-4aca-825d-7eb9a0308a47 -Dsaucelabs.user.id=serenitylabs

- serenitylabs / closet-fiducial-craze