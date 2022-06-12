Angular is one of the most popular JavaScript libraries to build Web applications. First of all you will need is to install Angular on your machine.

# Install NodeJS

Angular bases its build environments on Node.js, and many of its features depend on NPM packages. Conveniently, the **Node Package Manager (NPM)** client is part of the default Node.js package.

1. Follow the link - https://nodejs.org/en/

 2. Download the node.js installer for Windows and install it.

 3. Select **Next** on the initial Node.js Setup Wizard screen.

![image](https://ccbill.com/kb/wp-content/uploads/2020/10/welcome-to-the-nodejs-setup-wizard.png.webp)

4. **Accept** the License Agreement and click **Next**.

![image](https://ccbill.com/kb/wp-content/uploads/2020/10/Nodejs-License-Agreement.png.webp)

5. Define the **destination folder** for the installation and select **Next**.

![image](https://ccbill.com/kb/wp-content/uploads/2020/10/Define-destination-folder-for-nodejs-installation.png.webp)

6. You can customize how to install available features. Make sure that the **npm package manager** is part of the installation bundle. Click **Next** to proceed.

![image](https://ccbill.com/kb/wp-content/uploads/2020/10/Choosing-features-for-nodejs-installation.png.webp)

7. Check the box if you would like to install tools for compiling native modules automatically. They are not mandatory and require an additional 3 GB of space. Select **Next** to continue.

![image](https://ccbill.com/kb/wp-content/uploads/2020/10/Tools-for-compiling-native-modules-automatically-option.png.webp)

8. Click **Install** to start the installation process.

![image](https://ccbill.com/kb/wp-content/uploads/2020/10/Ready-to-install-nodejs-screen.png.webp)

9. Once the installation is complete, select **Finish** to exit the Setup Wizard.

![image](https://ccbill.com/kb/wp-content/uploads/2020/10/Nodejs-setup-completed.png.webp)

10. Access the Windows Command Prompt (or PowerShell) and check the Node.js version:

`node -v`

The system confirms that Node.js **v16.15.1** is installed.

![Screenshot_13](https://user-images.githubusercontent.com/25723573/173236770-66339247-22c0-4971-9bc3-4e49e7cfe9cb.png)

11. To verify the NPM version, use the following command:

`npm -v`

The output shows you have installed NPM version **8.11.0.**

![Screenshot_14](https://user-images.githubusercontent.com/25723573/173236968-5b17c504-3f99-4bfb-8d96-1c785100759c.png)

# Install TypeScript
TypeScript makes JavaScript easier to maintain and understand. You can install TypeScript as an NPM package. The installation is optional, as it is not a prerequisite for developing an Angular application.

1. Access the Windows Command Prompt and install TypeScript with the following command:

`npm install -g typescript`

![Screenshot_15](https://user-images.githubusercontent.com/25723573/173237616-dff3f9e1-46db-4e44-9734-4b7d5e1699b1.png)

2. Once the installation is complete, verify the TypeScript version:

`tsc -v`

In this example, the TypeScript version is **4.7.3.**

![image](https://user-images.githubusercontent.com/25723573/173237693-58766f17-af3c-4bf5-9cf1-a1b49f282ce6.png)

# Install NVM

1. In order to install Node Version Manager tool in Windows environment we need to download .exe file.

https://github.com/coreybutler/nvm-windows/releases
And download the nvm-setup.zip file of the latest version.

![image](https://tecadmin.net/wp-content/uploads/2022/03/download-nvm-for-windows.png)

Extract the downloaded archive file from your system.

You will get a node-setup.exe file under the archive file. Double click the node-setup.exe file to begin the Node installation on Windows.

Follow the installation wizard to complete the installation of Node on Windows.

2. **Accept** the License Agreement and click **Next**

![Screenshot_1](https://user-images.githubusercontent.com/25723573/173239062-fda33d26-b477-47f1-97b2-87297859c05d.png)

![Screenshot_2](https://user-images.githubusercontent.com/25723573/173239070-102ed329-1074-409e-be41-ab01b9447c5d.png)

![Screenshot_3](https://user-images.githubusercontent.com/25723573/173239073-5513e2da-f3bd-4d3f-bee4-fc64624f1db5.png)

3. Click **Install** to start the installation process.

![Screenshot_4](https://user-images.githubusercontent.com/25723573/173239083-7df894a1-e80e-45e1-9cca-daa9fb90f9b8.png)

4. To verify the NVM version, use the following command:

`nvm -v`

![Screenshot_5](https://user-images.githubusercontent.com/25723573/173245421-c9acc66f-5d8b-43e2-b7c5-b5ac2cd024e1.png)

`nvm install 16`

![Screenshot_6](https://user-images.githubusercontent.com/25723573/173245454-143dbe19-f911-4e30-a8fd-63ab8b19a9ff.png)

# Install Angular CLI

The Angular command-line interface (CLI) tool allows you to initialize, develop, and manage your Angular applications. You can use the NPM package manager to install the Angular CLI.

1. Access the Windows Command Prompt and enter the following command:

`npm install -g @angular/cli`
`ng version`

![Screenshot_8](https://user-images.githubusercontent.com/25723573/173245689-d521de64-4b07-49db-93fd-77c38fb213ac.png)

2. Access your project’s root folder from the Windows Command Prompt and enter the following command:

`npm run start`

![Screenshot_9](https://user-images.githubusercontent.com/25723573/173252413-e909c19e-0008-4eb5-af11-92129e8d8978.png)

3. Use any browser to access your Angular local development server on localhost:4200:

http://localhost:4200/

![photo_2022-06-08_14-48-18](https://user-images.githubusercontent.com/25723573/173246077-6e31a90d-196e-495a-9260-deb9ad331e45.jpg)
