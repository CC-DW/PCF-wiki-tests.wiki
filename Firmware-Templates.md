## Firmware Template Cloning Instructions

The following page outlines the requirements and steps for generating a new firmware repository using the PCF library and it's corresponding microcontroller specific templates.

### Prequisites

Prior to generating a new firmware repository the following prequisites must have been met.

---
- A firmware number should have been raised on MRP as per the firmware numbering system as per **QDC098**.

- You must have already created a github account as per **section 1 of QWI0145**.

- You must have access to the Cursor Controls organisation as per **section 2 QWI0145**.

- You must have git installed on your PC as detailed in **section 5 of QWI0145**.

- It is suggested that you install a GUI based git manager such as [GitHub desktop](https://desktop.github.com/) or [Sourcetree](https://www.sourcetreeapp.com/).

- You must have the relevant IDE and toolchains installed for the microcontroller you're developing for e.g. MPLAB for PIC32 projects.

> [!TIP]
> You may also wish to install and use alternative text editors such as [VS Code](https://code.visualstudio.com/) and [Notepad++](https://notepad-plus-plus.org/) however this is not a requirement and is left to user preference.
---

### Firmware Template Cloning

Once the above prequisites have been met, follow the steps below to clone the relevant firmware template and configure it in preparation for application code development.

1. Select the appropriate microcontroller specific firmware template from the list at the bottom of this page, ensuring the correct variant is selected from those avaiable in the product family.

2. Using the github website, navigate to the [Cursor Controls](https://github.com/Cursor-Controls-Ltd) organisation and click on the [`New`](https://github.com/organizations/Cursor-Controls-Ltd/repositories/new) repository button.

3. Select the appropriate microcontroller specific template from the `Repository template` drop down box.

4. Set the `Owner` to Cursor-Controls-Ltd and name the repository using the following convention  `<Firmware Part Number>-<Project Name>`

5. Enter a description of the firmware based on the customer and project e.g. 'F&F Dual PAW O50'.

6. Ensure the repository is set to `Private` and click on the `Create Repository` button. 

    The github website may take a few seconds to generate the repository, after which your browser will be forwarded to the repository page. 

7. Using your prefered git client e.g. GitHub desktop or Sourcetree, clone the new repository localy. Immediately create a new `develop` branch and switch to it prior to modifying any files.

> [!WARNING]
> As per company policy on firmware development (see QWI0053) changes must not be made directly to the `main` branch of a repository. All changes must be made on the `develop`, or a relevant `feature` branch and peer reviewed before being released to `main`.


### Firmware Template Configuration

1. 

2. 

3. 


## Template Repositories

### Microchip PIC32 Templates
- [FF0002 - PIC32MM0256GPM064-I_PT](https://github.com/Cursor-Controls-Ltd/FF0002-PIC32MM0256GPM064-I_PT)
- [FF0003 - PIC32MM0256GPM048-I_PT](https://github.com/Cursor-Controls-Ltd/FF0003-PIC32MM0256GPM048-I_PT)
### Nordic NRF52 Templates 
- [FF0001 - nRF52820-QDAA](https://github.com/Cursor-Controls-Ltd/FF0001-nRF52820-QDAA)

