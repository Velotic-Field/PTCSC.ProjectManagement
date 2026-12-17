# PTCSC.ProjectManagement

This sample ThingWorx application manages projects and tasks by site and department. It demonstrates assigning owners, attaching files, tracking completion, and reporting by status and priority.

[Release v1.0.0](https://github.com/Velotic-Field/PTCSC.ProjectManagement/releases/tag/v1.0.0) · [User manual](https://github.com/Velotic-Field/PTCSC.ProjectManagement/releases/download/v1.0.0/PTCSC.ProjectManagement_V1.0.0_UserManual.docx)

## Requirements

Install the base building blocks first. The manual lists ThingWorx 9.3.4 and Common Building Blocks and Solution Framework 1.2.0. The attached entity exports identify ThingWorx 9.4.0 as their export version. Check import compatibility with your target instance.

## Install the three blocks

Import the XML files from the release using Composer, in this order.

1. `PTCSC.ProjectManagement_V1.0.0.xml` provides the abstract project, task, and attachment model.
2. `PTCSC.ProjectManagementImpl_V1.0.0.xml` provides the implementation and file storage.
3. `PTCSC.ProjectManagementUI_V1.0.0.xml` provides the mashups and UI services.

## Try the sample

Open `PTCSC.ProjectManagementUI.Main_MU`, select a site and department, and choose **List Projects**. Create a test project, add a task and an attachment, then open **Reports** to see how status and priority appear in the charts.

Use the configuration tables on `PTCSC.ProjectManagementImpl.Manager` to change lists such as project state, status, and priority, task categories, and site locations. The user manual covers menu configuration and the underlying Data Tables.

<!-- VELOTIC-LEGAL-START (INTERIM) -->
### Disclaimer
This sample code is not a Velotic product, is not supported by Velotic, and has not been reviewed for security. Velotic will not accept support cases for it and has no obligation to maintain, update or fix it. It was written for specific product versions at a specific point in time and may not work with other versions. You assume all risk of using it, including security risk.

### License
Licensed under the MIT License (see LICENSE). Copyright © 2026 InnovatePro Management USA LLC d/b/a Velotic.
<!-- VELOTIC-LEGAL-END -->
