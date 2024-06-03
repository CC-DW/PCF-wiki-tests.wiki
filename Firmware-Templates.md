## Firmware Template Cloning Instructions

The following page outlines the requirements and steps for generating a new firmware repository using the PCF library and it's corresponding microcontroller specific templates.

### Prequisites

Prior to generating a new firmware repository the following prequisites must have been met.

- A firmware number should have been raised on MRP as per the firmware numbering system as per **QDC098**.

- You must have already created a github account as per **section 1 of QWI0145**.

- You must have access to the Cursor Controls organisation as per **section 2 QWI0145**.

- You must have git installed on your PC as detailed in **section 5 of QWI0145**.

- It is suggested that you install a GUI based git manager such as [GitHub desktop](https://desktop.github.com/) or [Sourcetree](https://www.sourcetreeapp.com/).

- You must have the relevant IDE and toolchains installed for the microcontroller you're developing for e.g. MPLAB for PIC32 projects.

- You must have cloned a copy of the PCF library, FF0000 localy to your PC using your prefered git manager.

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
---

### Firmware Template Configuration

Once the relevant firmware repository has been created and cloned to your PC, the following steps must be completed to configure it prior to beginign apllication development.

1. Using your prefered git manager, pull the latest version of the FF0000 PCF library and switch the the latest commit on the main branch.

2. Open the newly created firmware repository using the relevant IDE and rename the project in line with your firmware number.

    > [!NOTE]
    > The project name should be the firmware number only and should not contain the firmware revision or description.

3. Save the project and, using your prefered IDE or text editor, open the project folder.

4. Open the microcontroller specific config header found in `<Firmware Number>\src\pcf_config\<MCU Number>.h`

5. Update the following details under `FIRMWARE INFORMATION`
    - `PCF_LIBRARY_DEPENDENCY_VERSION` - Enter the latest PCF version compatible with your microcontroller using the [PCF Compatibility Matrix](https://github.com/CC-DW/PCF-wiki-tests/wiki/Compatibiltiy-Matrix) as reference.
    - `FIRMWARE_NUMBER` - Enter the MRP firmware part number.
    - `FIRMWARE_DESCRIPTION` - Enter the firmware description as entered when creating the git repository.
    - `FIRMWARE_IS_PRE_PRODUCTION` - Set to `TRUE` or `FALSE` accordingly.

7. Update the firmware version number fields in accorance with the current firmware revision.
    > [!NOTE]
    > Different fields will be made avaialble or unavailable based on the value of `FIRMWARE_IS_PRE_PRODUCTION', all fields not masked by the ifdef must be completed.

8. Save all changes and confirm that the firmware builds using the relevant IDE.

Once the above steps have been completed, commit the changes to the develop branch with a relevant commit message. The firmware repository is now ready for applicaation mode development.

## Template Repositories

### Microchip PIC32 Templates
- [FF0002 - PIC32MM0256GPM064-I_PT](https://github.com/Cursor-Controls-Ltd/FF0002-PIC32MM0256GPM064-I_PT)
- [FF0003 - PIC32MM0256GPM048-I_PT](https://github.com/Cursor-Controls-Ltd/FF0003-PIC32MM0256GPM048-I_PT)
### Nordic NRF52 Templates 
- [FF0001 - nRF52820-QDAA](https://github.com/Cursor-Controls-Ltd/FF0001-nRF52820-QDAA)

