# cryptic-device
#### Python Microservice for the community project Cryptic

### *Device*
#### Explanation of dict keys:
1. **user_uuid** is the unique identifier for a user account in the game.
2. **device_uuid** is the unique identifier for a device.
3. **name** is the new name for changing a device's name.

#### User Endpoints:
* Endpoint **['device', 'create']** is to create a new device:

    ***Input:***

        {}

    ***Returns:***

        {
            "owner": "5f5ec275-f509-436a-a2b2-0800c8794c86",
            "name": "titan",
            "power": 1,
            "uuid": "b927ad20-b367-47a1-8a0e-31f83539b7ef",
            "powered_on": true
        }

    ***Errors:***

        {"error": "already_own_a_device", "origin": "user"}

* Endpoint **['device', 'all']** is to get a list of all devices:

    ***Input:***

        {}

    ***Returns:***

        {
            "devices": [
                {
                    "owner": "5f5ec275-f509-436a-a2b2-0800c8794c86",
                    "name": "titan",
                    "power": 1,
                    "uuid": "b927ad20-b367-47a1-8a0e-31f83539b7ef",
                    "powered_on": true
                }
            ]
        }


* Endpoint **['device', 'info']** is to get information about a device:

    ***Input:***

        {
            "device_uuid": "b927ad20-b367-47a1-8a0e-31f83539b7ef"
        }

    ***Returns:***

        {
            "owner": "5f5ec275-f509-436a-a2b2-0800c8794c86",
            "name": "titan",
            "power": 1,
            "uuid": "b927ad20-b367-47a1-8a0e-31f83539b7ef",
            "powered_on": true
        }

    ***Errors:***

        {"error": "device_not_found", "origin": "user"}

* Endpoint **['device', 'ping']** is to check if a device is powered on:

    ***Input:***

        {
            "device_uuid": "b927ad20-b367-47a1-8a0e-31f83539b7ef"
        }

    ***Returns:***

        {
            "online": true
        }

    ***Errors:***

        {"error": "device_not_found", "origin": "user"}

* Endpoint **['device', 'power']** is to turn a device on/off:

    ***Input:***

        {
            "device_uuid": "b927ad20-b367-47a1-8a0e-31f83539b7ef"
        }

    ***Returns:***

        {
            "owner": "5f5ec275-f509-436a-a2b2-0800c8794c86",
            "name": "titan",
            "power": 1,
            "uuid": "b927ad20-b367-47a1-8a0e-31f83539b7ef",
            "powered_on": false
        }

    ***Errors:***

        {"error": "device_not_found", "origin": "user"}
        {"error": "permission_denied", "origin": "user"}

* Endpoint **['device', 'change_name']** is to change the name of a device:

    ***Input:***

        {
            "device_uuid": "b927ad20-b367-47a1-8a0e-31f83539b7ef",
            "name": "foobar"
        }

    ***Returns:***

        {
            "owner": "5f5ec275-f509-436a-a2b2-0800c8794c86",
            "name": "foobar",
            "power": 1,
            "uuid": "b927ad20-b367-47a1-8a0e-31f83539b7ef",
            "powered_on": true
        }

    ***Errors:***

        {"error": "device_not_found", "origin": "user"}
        {"error": "permission_denied", "origin": "user"}

* Endpoint **['device', 'delete']** is to delete a device:

    ***Input:***

        {
            "device_uuid": "b927ad20-b367-47a1-8a0e-31f83539b7ef"
        }

    ***Returns:***

        {
            "ok": true
        }

    ***Errors:***

        {"error": "device_not_found", "origin": "user"}
        {"error": "permission_denied", "origin": "user"}

* Endpoint **['device', 'spot']** is to get a random device:

    ***Input:***

        {}

    ***Returns:***

        {
            "owner": "5f5ec275-f509-436a-a2b2-0800c8794c86",
            "name": "titan",
            "power": 1,
            "uuid": "b927ad20-b367-47a1-8a0e-31f83539b7ef",
            "powered_on": true
        }


#### Microservice Endpoints:
* Endpoint **['device', 'exist']** is to check if a device exists:

    ***Input:***

        {
            "device_uuid": "b927ad20-b367-47a1-8a0e-31f83539b7ef"
        }

    ***Returns:***

        {
            "exist": true
        }


* Endpoint **['device', 'owner']** is to get the owner of a device:

    ***Input:***

        {
            "device_uuid": "b927ad20-b367-47a1-8a0e-31f83539b7ef"
        }

    ***Returns:***

        {
            "owner": "5f5ec275-f509-436a-a2b2-0800c8794c86"
        }

    ***Errors:***

        {"error": "device_not_found", "origin": "user"}

### *File*
#### Explanation of dict keys:
1. **user_uuid** is the unique identifier for a user account in the game.
2. **device_uuid** is the unique identifier for a device.
3. **file_uuid** is the unique identifier for a file of a device.
4. **filename** is the name of a file.
5. **content** is the content of a file.

#### User Endpoints:
* Endpoint **['file', 'create']** is to create a new file:

    ***Input:***

        {
            "device_uuid": "b927ad20-b367-47a1-8a0e-31f83539b7ef",
            "filename": "test.txt",
            "content": "Hello World!"
        }

    ***Returns:***

        {
            "filename": "test.txt",
            "device": "b927ad20-b367-47a1-8a0e-31f83539b7ef",
            "uuid": "cabe8f66-96ac-45ad-8f94-44f54493f8f5",
            "content": "Hello World!"
        }

    ***Errors:***

        {"error": "device_not_found", "origin": "user"}
        {"error": "permission_denied", "origin": "user"}
        {"error": "file_already_exists", "origin": "user"}

* Endpoint **['file', 'all']** is to get all files of a device:

    ***Input:***

        {
            "device_uuid": "b927ad20-b367-47a1-8a0e-31f83539b7ef"
        }

    ***Returns:***

        {
            "files": [
                {
                    "filename": "test.txt",
                    "device": "b927ad20-b367-47a1-8a0e-31f83539b7ef",
                    "uuid": "cabe8f66-96ac-45ad-8f94-44f54493f8f5",
                    "content": "Hello World!"
                }
            ]
        }

    ***Errors:***

        {"error": "device_not_found", "origin": "user"}
        {"error": "permission_denied", "origin": "user"}

* Endpoint **['file', 'info']** is to get information about a file:

    ***Input:***

        {
            "device_uuid": "b927ad20-b367-47a1-8a0e-31f83539b7ef",
            "file_uuid": "cabe8f66-96ac-45ad-8f94-44f54493f8f5"
        }

    ***Returns:***

        {
            "filename": "test.txt",
            "device": "b927ad20-b367-47a1-8a0e-31f83539b7ef",
            "uuid": "cabe8f66-96ac-45ad-8f94-44f54493f8f5",
            "content": "Hello World!"
        }

    ***Errors:***

        {"error": "device_not_found", "origin": "user"}
        {"error": "permission_denied", "origin": "user"}
        {"error": "file_not_found", "origin": "user"}

* Endpoint **['file', 'move']** is to rename a file:

    ***Input:***

        {
            "device_uuid": "b927ad20-b367-47a1-8a0e-31f83539b7ef",
            "file_uuid": "cabe8f66-96ac-45ad-8f94-44f54493f8f5",
            "filename": "foobar"
        }

    ***Returns:***

        {
            "filename": "foobar",
            "device": "b927ad20-b367-47a1-8a0e-31f83539b7ef",
            "uuid": "cabe8f66-96ac-45ad-8f94-44f54493f8f5",
            "content": "Hello World!"
        }

    ***Errors:***

        {"error": "device_not_found", "origin": "user"}
        {"error": "permission_denied", "origin": "user"}
        {"error": "file_not_found", "origin": "user"}
        {"error": "file_already_exists", "origin": "user"}

* Endpoint **['file', 'update']** is to update the content of a file:

    ***Input:***

        {
            "device_uuid": "b927ad20-b367-47a1-8a0e-31f83539b7ef",
            "file_uuid": "cabe8f66-96ac-45ad-8f94-44f54493f8f5",
            "content": "asdf1234"
        }

    ***Returns:***

        {
            "filename": "test.txt",
            "device": "b927ad20-b367-47a1-8a0e-31f83539b7ef",
            "uuid": "cabe8f66-96ac-45ad-8f94-44f54493f8f5",
            "content": "asdf1234"
        }

    ***Errors:***

        {"error": "device_not_found", "origin": "user"}
        {"error": "permission_denied", "origin": "user"}
        {"error": "file_not_found", "origin": "user"}

* Endpoint **['file', 'delete']** is to delete a file:

    ***Input:***

        {
            "device_uuid": "b927ad20-b367-47a1-8a0e-31f83539b7ef",
            "file_uuid": "cabe8f66-96ac-45ad-8f94-44f54493f8f5"
        }

    ***Returns:***

        {
            "ok": true
        }

    ***Errors:***

        {"error": "device_not_found", "origin": "user"}
        {"error": "permission_denied", "origin": "user"}
        {"error": "file_not_found", "origin": "user"}
