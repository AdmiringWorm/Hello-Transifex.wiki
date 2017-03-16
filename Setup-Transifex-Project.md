# Setup the transifex project

I'm going to assume you've already created an account on https://transifex.com.

# 1. Create an organization
The first thing that needs to be done is to create an organization that the project will reside in.
This can be done by clicking on down arrow next to your profile picture after you've logged in and click on `Create Organization`.
![](https://cdn.rawgit.com/AdmiringWorm/Hello-Transifex/c90be06b98ad8d45d7364baf5b7f24174758c4c1/Graphics/Create%20Transifex%20Project/Step01%20-%20Create%20an%20Organization.png)

This will provide you with the following page where all boxes needs to be filled in (*NOTE: Business phone in this instance is the numerical value of Not Available*)
![](https://cdn.rawgit.com/AdmiringWorm/Hello-Transifex/c90be06b98ad8d45d7364baf5b7f24174758c4c1/Graphics/Create%20Transifex%20Project/Step02%20-%20Fill%20in%20Organization%20details.png)

If this organization is only to support open source content, you will also need to click on the `Click here` link shown in the previous screenshot, that will provide a checkbox you'll need to check.
![](https://cdn.rawgit.com/AdmiringWorm/Hello-Transifex/c90be06b98ad8d45d7364baf5b7f24174758c4c1/Graphics/Create%20Transifex%20Project/Step03%20-%20Enable%20only%20Open%20Source%20Content.png)

## 2. Create your first project
After you've created the organization you'll be presented with another page where you can create a new project:
![](https://cdn.rawgit.com/AdmiringWorm/Hello-Transifex/c90be06b98ad8d45d7364baf5b7f24174758c4c1/Graphics/Create%20Transifex%20Project/Step04%20-%20Create%20a%20new%20project.png)

After clicking on that link you'll be provided with another page where you can put in the details of the project you want translated (All shown boxes is required on open source projects).
![](https://cdn.rawgit.com/AdmiringWorm/Hello-Transifex/c90be06b98ad8d45d7364baf5b7f24174758c4c1/Graphics/Create%20Transifex%20Project/Step05%20-%20Fill%20in%20necessary%20project%20details.png)
![](https://cdn.rawgit.com/AdmiringWorm/Hello-Transifex/c90be06b98ad8d45d7364baf5b7f24174758c4c1/Graphics/Create%20Transifex%20Project/Step05%20-%20Fill%20more%20project%20details.png)

## 3. Upload your first resource
When the project have been created you're ready to upload your first resource file, you'll be presented with the following page where you'll need to press the `Upload File` button:
![](https://cdn.rawgit.com/AdmiringWorm/Hello-Transifex/c90be06b98ad8d45d7364baf5b7f24174758c4c1/Graphics/Create%20Transifex%20Project/Step06%20-%20Upload%20the%20initial%20translation%20file(s).png)

This will present you with the following page where you can drag-and-drop the resource file you want to upload, or click the `Select Resources` button to browse for the file.
![](https://cdn.rawgit.com/AdmiringWorm/Hello-Transifex/c90be06b98ad8d45d7364baf5b7f24174758c4c1/Graphics/Create%20Transifex%20Project/Step07%20-%20Select%20the%20resource.png)
![](https://cdn.rawgit.com/AdmiringWorm/Hello-Transifex/c90be06b98ad8d45d7364baf5b7f24174758c4c1/Graphics/Create%20Transifex%20Project/Step08%20-%20Select%20the%20resource.png)

After you've selected the file you will be presented with a dialog where you need to specify the resource name, and the file format to use for the resource file (These are often automatically filled in)
![](https://cdn.rawgit.com/AdmiringWorm/Hello-Transifex/c90be06b98ad8d45d7364baf5b7f24174758c4c1/Graphics/Create%20Transifex%20Project/Step09%20-%20Set%20resource%20name%20and%20File%20Format.png)

## 4. Set up automatic update of source file
When you're done adding the resource file you'll get redirected to a new page where you see a list of all your resources for this project.
From here you can add more resources (repeating the above steps) or set a url to monitor for a updated resource file.
![](https://cdn.rawgit.com/AdmiringWorm/Hello-Transifex/c90be06b98ad8d45d7364baf5b7f24174758c4c1/Graphics/Create%20Transifex%20Project/Step10%20-%20Resource%20created%20and%20can%20be%20translated.png)

Since I didn't wish to upload my resource file(s) manually each time I had updated it, and don't need it to be available right away (Auto update checks for updated resource once per day) I chose to add a url to monitor.
So let's click on the `Auto update resources` which opens the following dialog where you can add a url for all the resources you currently have added.
![](https://cdn.rawgit.com/AdmiringWorm/Hello-Transifex/c90be06b98ad8d45d7364baf5b7f24174758c4c1/Graphics/Create%20Transifex%20Project/Step11%20-%20Set%20url%20that%20should%20be%20monitored%20for%20updated%20resource.png)

The url I added was the direct raw link to the resource file on the develop branch (I tried first just to the blob, but that didn't work).
So I ended up with the following url added: https://github.com/AdmiringWorm/Hello-Transifex/raw/develop/src/Hello-Transifex/Properties/Resources.resx

This completes the set up of the project, see the [[Initialize Project]] for how the transifex client was used to set up the necessary configuration needed to pull (and push) the resource files used in this project.