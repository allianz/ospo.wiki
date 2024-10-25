In open source projects that receive significant contributions from external contributors, recognition and acknowledgment can be meaningful ways to build community and express appreciation. By default, contributors (or their employers) hold copyright on their contributions, whether or not we note that publicly, and the commit log is the most accurate record of their work. Under the terms of the Corporate CLA and Individual CLA, contributors own the copyright to their work and merely license it to the project. But it's reasonable to want special public credit for your work. To that end, contributors may be recognized in a project's AUTHORS file.

Rather than attempting to modify the headers for the project to list every single contributor, follow these steps to create additional visibility for contributor acknowledgment. Again, the git history will be the best source of truth as to copyright ownership for each contribution.

1. Update the copyright statements in your LICENSE file and all file headers to list "The [Project] Authors" rather than "Allianz":

   **Before**: Copyright 2014 Allianz

   **After**: Copyright 2014 The [Project Name] Authors.

2. Create a top-level file named AUTHORS, which will identify the copyright holders of the project. For contributions made under a [Corporate CLA](https://developers.google.com/open-source/cla/corporate), then the copyright belongs to that organization. If it was made under an [Individual CLA](https://developers.google.com/open-source/cla/individual), the submitter has indicated that they own the copyright.

   ```

   # This is the list of [Project Name]'s significant contributors.
   #
   # This does not necessarily list everyone who has contributed code,
   # especially since many employees of one corporation may be contributing.
   # To see the full list of contributors, see the revision history in
   # source control.
   Allianz
   Ada Lovelace
   Nikola Tesla
   ...

   ```

   It is not necessary to proactively list the contributor for every single contribution you receive. Rather, it is sufficient to add 
   contributors when they request to be added. Adding contributors to the AUTHORS file is entirely within the project's discretion and has no 
   implications for copyright ownership.

***
Based on the "[Authors File](https://opensource.google/documentation/reference/releasing/authors)" from open source guidelines by Google LLC, licensed under CC-BY
