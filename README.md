# PTCSC.ProjectManagement

This sample ThingWorx application manages projects and tasks by site and department. It demonstrates assigning owners, attaching files, tracking completion, and reporting by status and priority.

[Release v1.0.0](https://github.com/Velotic-Field/PTCSC.ProjectManagement/releases/tag/v1.0.0) ? [User manual](https://github.com/Velotic-Field/PTCSC.ProjectManagement/releases/download/v1.0.0/PTCSC.ProjectManagement_V1.0.0_UserManual.docx)

## Requirements

Install the PTC base building blocks first. The manual lists ThingWorx 9.3.4 and PTC Common Building Blocks and Solution Framework 1.2.0. The attached entity exports identify ThingWorx 9.4.0 as their export version. Check import compatibility with your target instance.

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
MIT License

Copyright (c) 2026 InnovatePro Management USA LLC d/b/a Velotic

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
<!-- VELOTIC-LEGAL-END -->
