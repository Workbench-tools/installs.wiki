After installation symfony application with docker ([installation source](https://github.com/Workbench-tools/installs/tree/master/docker-symfony)) need some configuration for PHPStorm to work with Xdebug.

Current PHPStorm version 2020.1.1


### **File -> Settings -> Languages & Frameworks**

### **PHP**

CLI Interpreter ...

Add interpreter press +

Choose From Docker, Vagrant, VM...

Setup your remote interpreter and press OK.

![interpreter-setup-1](https://user-images.githubusercontent.com/17720529/86539966-a447c800-bf09-11ea-8860-a7efe48605d7.png)

Setup your CLI Interpreter press OK.

![interpreter-setup-2](https://user-images.githubusercontent.com/17720529/86540027-38199400-bf0a-11ea-97f5-9f6245776c4a.png)

Choose just created interpreter.

![choosing-interpreter](https://user-images.githubusercontent.com/17720529/86540062-acecce00-bf0a-11ea-8673-0c1cff9a5774.png)

### **Debug**

Set debug port to 9001.

![debug-port-setup](https://user-images.githubusercontent.com/17720529/86540072-bf670780-bf0a-11ea-81e5-ea3ed2c6e626.png)

### **Server**

Create new server.

![server-setup](https://user-images.githubusercontent.com/17720529/86540083-e9202e80-bf0a-11ea-9722-a1da6fb06a34.png)

### **Test Frameworks**

Add remote interpreter.

![phpunit-remote](https://user-images.githubusercontent.com/17720529/86540122-2f758d80-bf0b-11ea-80a0-72f0f69932b3.png)

Choose interpreter.

![phpunit-add-interpreter](https://user-images.githubusercontent.com/17720529/86540128-5207a680-bf0b-11ea-8888-28e08fcbd455.png)

Setup phpunit.

![phpunit-interpreter-setup](https://user-images.githubusercontent.com/17720529/86540138-6ea3de80-bf0b-11ea-90eb-e6876af0795d.png)


Press Apply and OK to close settings.


### **Run -> Edit Configurations...**

Add new phpunit configuration.

![phpunit-add-tests](https://user-images.githubusercontent.com/17720529/86540175-d5c19300-bf0b-11ea-9ccc-670840f9d7aa.png)

Setup configuration for tests.

![phpunit-tests-setup](https://user-images.githubusercontent.com/17720529/86540186-f12c9e00-bf0b-11ea-9dfa-562f20e79331.png)


### **Testing Xdebug**

To test if everything work start your application running command `bin/inti.sh`

![init](https://user-images.githubusercontent.com/17720529/86540690-eaa02580-bf0f-11ea-981a-0a8dd444daf8.png)

Add break point in IndexController.

![index-controller-break-point](https://user-images.githubusercontent.com/17720529/86540355-41583000-bf0d-11ea-874c-182c8c9014bd.png)

And run tests configuration.

![tests-configuration](https://user-images.githubusercontent.com/17720529/86540373-60ef5880-bf0d-11ea-87b6-884ff4889c2a.png)

If everything good xdebug will stop on break point.

Also in your browser type **http://localhost:8000/index** and press enter. That should work too.


Next add break point within your IndexCommand execute method.

![index-command](https://user-images.githubusercontent.com/17720529/86540541-d7408a80-bf0e-11ea-9960-f99c06c0b80c.png)

Connect to container run command in terminal `docker-compose exec php_debug_app bash`

![connect-to-container](https://user-images.githubusercontent.com/17720529/86540590-4322f300-bf0f-11ea-91ab-f3aa4562b1ff.png)

And within container run command `bin/console IndexCommand`

![run-command](https://user-images.githubusercontent.com/17720529/86540567-1242be00-bf0f-11ea-9175-47e735e1e7b9.png)
