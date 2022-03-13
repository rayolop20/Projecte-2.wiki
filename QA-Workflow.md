## **Index**

[**Production Workflow**](https://github.com/rayolop20/Projecte-2/wiki/QA-Workflow#production-workflow)

* **Pre-Production: Defining Concept and Documentation**
* **Production: Vertical Slice and Alpha**
* **Post-Production:**

[**QA Software**](https://github.com/rayolop20/Projecte-2/wiki/QA-Workflow#qa-software)

* **App veyor**
* **MMGR**
* **Visual Studios' Diagnostic Tools**

[**Milestone Delivery Protocol**](https://github.com/rayolop20/Projecte-2/wiki/QA-Workflow#milestone-delivery-protocol)

* **Internal**
* **External**

[**Bugs**](https://github.com/rayolop20/Projecte-2/wiki/QA-Workflow#bugs)

* **Github Issues**
* **Testing and Reporting Workflow**
* **Bug Fixing**
* **Reporting Bugs**
* **Labels**

[**Process for Quality Assurance and Quality Testing**](https://github.com/rayolop20/Projecte-2/wiki/QA-Workflow#process-for-quality-assurance-and-quality-testing)

* **Internal QA**
* **External QA**

## **Production Workflow**

Each stage in production will slightly differ between test procedures, as we need to fully test each build before releasing.

### **Pre-Production: Defining Concept and Documentation**

During the period of pre-production we have documented all the necessary information and concepts needed to start production. We have a solid idea, well defined.A Pitch presentation has also been done for investors. We cleaned the base code and implemented the base functions for 2D games, this will help for next production stage, as we will have the base work done. 

**Workflow**

* Weekly meetings

* Task revision

### **Production: Vertical Slice and Alpha**

**Workflow**

### **Post-Production:**

**Workflow**

## **QA Software**

* **AppVeyor**

![](https://github.com/rayolop20/Projecte-2/blob/main/Docs/Wiki_Files/QA_Workflow/Appveyor_Logo.png)

AppVeyor is a tool for projects with continuous code integration. It is used to keep track of each commit and save different build versions. It will automatically compile our repository and checks if the latest commit has any compile errors. Uploading commits with errors will trigger an automatic email to all team members informing about the situation.

This app will be really useful to know if our lastet commit runs properly or if we need to revert to a previous build in order to keep working. 

* **MMGR**

MMGR is a small C++ library that keeps track of any memory locations that have not been released causing a memory leak. This will help us solving any memory leak issues before releasing a final build.

* **Visual Studios' Diagnostic Tools**

Visual Studios’ Diagnostic Tool is used to check if there is a high memory usage. Using this toll it is possible to avoid different errors and bugs that may cause a high memory usage, therefore slowing our game performance.

![](https://github.com/rayolop20/Projecte-2/blob/main/Docs/Wiki_Files/QA_Workflow/VS_LogoB.png)

## **Milestone Delivery Protocol**

With a strict weekly mindset, we can control any problems that may occur during production allowing us to adapt and reschedule any features. 

* **Internal**

* **External**

* Veritcal Slice
  * Due date:

* Alpha
  * Due date:

* Gold
  * Due date:

## **Bugs**

* **Github Issues**

Bugs are common in evert programming project, therefore they need to be managed properly. They are unexpected and require time to fix. It is always a tedious job to check each bug, in order to avoid being overwhelmed by a huge amount of bugs we need to keep track and fix them as soon as they are found. There is no possible way to determine how much time will be needed to fix every bug we may encounter, that is something we need to keep in mind during our project development.

Releases will be teseted and bugs will get reported into Github Issues. Bug Reports will follow a solid template, in order to keep the issue clear and easy to understand.

* **Testing and Reporting Workflow**

Each bug needs to be reviewed and reported, in order to keep an easy workflow we have develop a diagram:

![](https://github.com/rayolop20/Projecte-2/blob/main/Docs/Wiki_Files/QA_Workflow/Reporting%20Workflow.png)

* **Bug Fixing**

Bug fixing commits will occur in the Bug-Fix Branch. After all bugs have been adressed, the QA lead will ensure they are finally fixed and no new bugs have been created in the process of fixing bugs, finally it will be merged into the master branch. 

* **Reporting Bugs**

The tool to report bugs will be Github Issues. To report a bug we need to use the green button "New Issue" and fill the template with the proper information, describing everything needed to know about the bug. If necessary an extra label can be added to an issue, providing important information related to the bug.

* **Labels**

![](https://github.com/rayolop20/Projecte-2/blob/main/Docs/Wiki_Files/QA_Workflow/BugLabels.png)

* **Graphical:** Graphical bug

* **Game Stop:** Bug stops gameplay

* **Game Break:** Bug breaks the game

* **Testing:** The fix is being tested

* **Bug Fixed:** Bug has been fixed

* **Gameplay Crash:** Bug breaks the game when it happens

* **Help Needed:** Help is needed in order to fix the bug

* **Valid** It is a bug

* **Invalid:** This is not a bug

* **Important** This bug needs a fast fix

* **Not important** Can be left for some time

* **Question:** More information about the bug is needed

* **Wont Fix** Bug won't be fixed

## **Process for Quality Assurance and Quality Testing**

* **Internal QA**



* **External QA**
