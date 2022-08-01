## How to Add Copyright and Licensing Information
 
Copyright notices shall be present in all files and kept up to date.
 
This document covers adding copyright and licensing information and related frequently asked questions.
 
In FOSSology, copyright and Licensing information can be added to a file in 2 methods:
 
1. Comment headers
3. DEP5
 
## Comment headers
 
To implement this method, each file must contain comments at the top of the file that declare that file’s copyright and licensing information.
 
Suppose a file is not a plain text file or does not permit the inclusion of comments. In that case, the comment header that declares the file’s copyright and licensing information should be in an adjacent file of the same name with the additional extension `.license`.
 
For example, if the original file is `cat.jpg`, the adjacent file will be `cat.jpg.license`.
 
The comment header MUST contain at least one `SPDX-FileCopyrightText` and `SPDX-License-Identifier` tag. A tag is followed by a colon, followed by a text value, and terminated by a newline.
 
An example of a comment header:
```
# SPDX-FileCopyrightText: © 2021 Siemens AG
 
# SPDX-License-Identifier: GPL-2.0-only
```
 
## DEP5
 
In a DEP5 file, you can add information about copyrights and licenses.
 
The `DEP5` file is stored in the `.reuse/` directory in the root of the Project (i.e., `.reuse/dep5`).
 
In FOSSology, we are mainly using DEP5 for declaring copyright and licensing information of `testdata` and `debian` files.
 
### DEP5 file syntax we FOLLOW
 
There are 2 paragraphs in `.reuse/dep5`.
- Header paragraph
- Files paragraph
 
#### Header paragraph
 
The following fields are present in the header paragraph.
```
Format: https://www.debian.org/doc/packaging-manuals/copyright-format/1.0/
 
Upstream-Name: FOSSology
 
Source: https://github.com/fossology/fossology/
 
Upstream-Contact: FOSSology <fossology@fossology.org>
 
Disclaimer: <text> This file is offered as-is, without any warranty. </text>
```
#### Files paragraph
 
```
Files: Path of the file
Copyright: Copyright information
License: License information
```
 
## Copyright information syntax we FOLLOW
 
The copyright information should contain:
 
1. Copyright symbol - ©
2. Year - single year, multiple years, or a span of years.
3. Name of the copyright holder.
4. Contact address of the copyright holder - it should be in between angle brackets.
 
Syntax we follow for copyright information - `SPDX-FileCopyrightText: [year] [copyright holder] <[contact address]>`
 
### How to add multiple copyrights?
 
Multiple copyrights can be added by multiple `SPDX-FileCopyrightText` tags.
 
### Which years do I include in the copyright information?
 
There are three options for you to choose from:
 
- The year of initial publication.
 
- The year of the latest publication.
 
- All years of publications, either as the range (e.g., 2020-2022) or as separate entries (e.g., 2020, 2021, 2022).
 
## Best practice for licensing information
 
The licensing information should contain a valid SPDX License Expression describing the licensing of the file.
 
For example, `SPDX-License-Identifier: GPL-2.0-only`.
 
### How do I declare multi-licensing?
 
You can Composite multiple license expressions in 3 ways:
 
- OR - If presented with a choice between two or more licenses, use the disjunctive binary “OR” operator to construct a new license expression, where both the left and right operands are valid license expression values. For example, `SPDX-License-Identifier: GPL-2.0-only OR MIT`.
 
- AND - If required to comply with two or more licenses simultaneously, use the conjunctive binary “AND” operator to construct a new license expression, where both the left and right operands are valid license expression values. For example, `SPDX-License-Identifier: GPL-2.0-only AND MIT`.
 
- WITH - Sometimes, a set of license terms apply except under special circumstances. In this case, use the binary “WITH” operator to construct a new license expression representing the special exception situation. A valid \<license-expression> is where the left operand is a \<simple-expression> value and the right operand is a <license-exception-id> that represents the special exception terms. For example, `SPDX-License-Identifier: GPL-2.0-only WITH Bison-exception-2.2`.
 
## License File
 
License files for licenses declared in files should be placed in the `LICENCES/` directory at the root of the Project.
 
The name of the License File must be the SPDX License Identifier of the license, followed by an appropriate file extension.
 
For example, `LICENSES/GPL-2.0-only.txt`.
 
The License File must be in plain text format.
 
### Should I put comment headers in my license file?
No, you should not edit the license file.
 
## Confirm REUSE compliance
 
FOSSology codebase is compliant with [REUSE](https://reuse.software) Standard.
 
Use the [REUSE tool](https://github.com/fsfe/reuse-tool) to check whether you did everything correctly.
 
To make the tool ignore a specific section containing strings that may falsely be detected as copyright or license statements, you can wrap it within the two comments `REUSE-IgnoreStart` and `REUSE-IgnoreEnd`.