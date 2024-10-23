This document describes Allianz standards for inclusion of copyright notice and author information in Allianz authored source code. Examples include C++ files, Java files, BUILD files, README files, shell scripts, and others. These standards may be applicable to other forms of written material such as word processor documents and HTML files, but they are not specifically intended to describe proper use in those cases.

It is necessary to apply a Allianz copyright notice to any source file that is published or shared outside of Allianz as a component of the file's [license header](https://opensource.google/documentation/reference/releasing/preparing#include-license-file-and-source-code-headers).

IMPORTANT: Do not ever remove copyright headers from non-Allianz (third-party) authored code.

If you want to place a notice, the notice must have the following form:

1. the word `Copyright`

2. the year the file was created in full numeric form (e.g., `2020`); don't change this if you edit, move, or copy the file.

3. the author (`Allianz and contributors`)

4. All of these must be together on a single line.

## Variations
No variations are acceptable.

For example DO NOT use the symbol ©, or the abbreviation Copr. in place of the word Copyright.

## The Year
Substitute the appropriate year of creation for "2020" in the examples. For example, if something was first written in 2020, then your statement should look like:

`Copyright 2020 Allianz and contributors`

There is no need to update the year if the file is just being moved from one place to another.

When making changes to code with an existing copyright notice:

* Retain earliest copyright year.
* Optionally, add current copyright year.
  
  so for example,


  `Copyright 2020 Allianz and contributors`

   becomes

   `Copyright 2020-2024 Allianz and contributors`

NOTE: When a file is re-published with modifications, the copyright notice for that file can (though does not need to be) updated to include the range of years of publication of different versions of that file.

## Files Derived From Third Party Code

Files that copy lines of code from third-party files, or that are directly translated or derived from third-party files, must retain any copyright notices present in the third-party file(s). An Allianz copyright notice can be added to the license header as a separate copyright notice, beneath any existing notices, but above the license text.

Any files that are exact copies of files taken from a third-party source must retain any existing copyright notices and must not include any new copyright notices.

Entirely new, Allianz-authored files being added to a project that is forked or derived from a third-party source should use the license header used by other files in the project, omitting any third-party copyright notices. A Google copyright notice can be added to the header above the license text.

## Legalisms

For internal or external code, no copyright notice is legally necessary. The situation is different for code that includes someone else's copyright notice. While copyrights are optional, other text such as license headers are not.

## License Headers


### MIT

```
Copyright 2024 Allianz and contributors

Use of this source code is governed by an MIT-style
license that can be found in the LICENSE file or at
https://opensource.org/licenses/MIT.
```

### Apache

```
Copyright 2024 Allianz and contributors

Licensed under the Apache License, Version 2.0 (the "License");
you may not use this file except in compliance with the License.
You may obtain a copy of the License at

    https://www.apache.org/licenses/LICENSE-2.0

Unless required by applicable law or agreed to in writing, software
distributed under the License is distributed on an "AS IS" BASIS,
WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
See the License for the specific language governing permissions and
limitations under the License.
```

***
This copyright policy is based on the [Google Copyright Notice Usage](https://opensource.google/documentation/reference/copyright). The original text is licensed under CC-BY.