# How to run demo by IntelliJ IDEA

#### 1. Clone from Repo.
```
	git clone https://github.com/jakeslee/TinyLog.git
```
#### 2. Open directory in IntelliJ IDEA.

Click File->Open.
![](images/1.open.png)

#### 3. Configurate project.

- Click setting button.
	![](images/2.clicksetting.png)
- Select project's SDK and output path.
	![](images/3.setProject.png)
- Add a module, then mark folder and add dependencies.
	![](images/4.markfolder.png)
    ![](images/5.dependencies.png)
	![5.1.selectlibpath.png](./images/5.1.selectlibpath.png)
	![5.2.added.png](./images/5.2.added.png)
- Add a Facets.
	![6.addWeb.png](images/6.addWeb.png)
    ![7.setModule4Artifact.png](images/7.setModule4Artifact.png)
	![8.setWeb.xmlPath.png](images/8.setWeb.xmlPath.png)
	![9.setResourcesPath.png](images/9.setResourcesPath.png)
	![10.setSrcPath.png](./images/10.setSrcPath.png)
- Add a artifacts for deployment. (If you haven't clicked 'Create Artifact' button, you can add one manually.)

	![11.addArtifact.png](./images/11.addArtifact.png)
	![12.setOutputLayout.png](./images/12.setOutputLayout.png)
- Add Tomcat's Lib to project.

	![17.addLib.png](./images/17.addLib.png)
	![18.selectLibPath.png](./images/18.selectLibPath.png)
	![19.addtomodule.png](./images/19.addtomodule.png)

#### 4. Edit Running configuration

- Click 'Run->Edit Configuration'

	![13.clickconfiguration.png](./images/13.clickconfiguration.png)
- Add a new Tomcat Server

	![14.addtomcatserver.png](./images/14.addtomcatserver.png)

- Select deployment tabpage, add the artifact.

	![15.selectdeploymenttab.png](./images/15.selectdeploymenttab.png)

- Run it.

	![16.run.png](./images/16.run.png)

