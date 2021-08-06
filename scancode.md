- Using Ninka wrapper written in cpp to wrap scancode around fossology.
- Installing ScanCode via `pip` and using as a command-line tool to detect `licenses`, `copyrights` both in source code and binary files.

- Changes done in the fossology database
  - Added four new tables
  - `scancode_copyright`: stores copyright statement scanned by scancode-toolkit
  - `scancode_author`: stores copyright author,email,URL scanned by scancode-toolkit
  - `scancode_copyright_event`: stores copyright statement deactivated by the user
  - `scancode_author_event`: stores copyright author,email,URL deactivated by the user

- Changes done on UI
  - Added scancode as a parametric agent

    ![image](https://user-images.githubusercontent.com/43489890/128523831-742882a8-6a91-497b-a91a-a997c885b67d.png)
 
  - Added scancode in license browser

    ![image](https://user-images.githubusercontent.com/43489890/128524232-090b61ce-490b-4ba8-b750-7bfd4b9515e5.png)

  - File view for license 

    ![image](https://user-images.githubusercontent.com/43489890/128524590-53e43b09-a0ce-42d4-b68a-a9c9e7337ca6.png)

  - Copyright bulk view

    ![image](https://user-images.githubusercontent.com/43489890/128524880-45547dcc-106d-42e0-861f-79f0b87d9ad0.png)

  - Email/URL/Author bulk view

    ![image](https://user-images.githubusercontent.com/43489890/128525206-303aa570-0a44-481a-933d-0f76a924ada3.png)

  - Copyright single file view
 
    ![image](https://user-images.githubusercontent.com/43489890/128525450-823cb24c-4930-4d92-b1bf-6d660dc1e4eb.png)

- List of tasks

   | category | task | status |
   |----------|------|--------|
   |template|Using scancode custom template| &#9745; |
   |license| license info scanned by scancode | &#9745; |
   |license DB|Reusing existing license in the fossology database| &#9745;|
   |license DB|Inserting new license in the fossology database| &#9745; |
   |license UI|Highlighting license relevance text| &#9745; |
   |license DB|Inserting new license key,full name, ref_url| &#9745; | 
   |license DB|Inserting license text for new license in fossology| &#9744; |
   |license report|Including scancode in the license report| &#9745;|
   |copyright|Creating new tables for copyright and author both on UI and DB| &#9745; |
   |copyright|copyright and author info scanned by scancode| &#9745; |
   |copyright|email and URL info scanned by scancode| &#9744; |
   |copyright DB|Populated newly created scancode database table| &#9745; |
   |copyright UI|copyright bulk view has scancode table populated| &#9745; |
   |copyright UI|Email/URL/Author bulk view has scancode table populated| &#9745; |
   |copyright UI|copyright single view has scancode integrated| &#9745; |
   |copyright UI|Highlight working for copyright| &#9744;|
   |copyright report|Including scancode copyright in the report| &#9744;|
   |scancode|Schedule scancode from bulk view space |&#9744;|

- How to test these changes
  - Fetch [sarita/newagent/scancode](https://github.com/itssingh/fossology/tree/sarita/newagent%2Fscancode) on your local by using command `$ git fetch https://github.com/itssingh/fossology sarita/newagent/scancode:scancode` and checkout to this branch.
  - [Install FOSSology from source](https://github.com/fossology/fossology/wiki/Install-from-Source)
  - Upload a file from Source/URL/VCS then select license or copyright under scancode-toolkit.

    *NOTE:* Email and URL is not working for now as scancode-toolkit doesn't provide these info by using custom template (PR is under WIP).

  - Check license browser/license single file view for license information.
  - check copyright bulk view or copyright single view for copyright information.
  - check author/email/url bulk view.
   *NOTE:* Please schedule fossology copyright as well in order to see copyright tables on UI (have to fix this).

- If you are facing problem in installing scancode, please install scancode-toolkit manually. The steps to install scancode-toolkit:

  - Install [Prerequisites](https://scancode-toolkit.readthedocs.io/en/latest/getting-started/install.html#prerequisites)

    *NOTE:* scancode supports all Python versions from 3.6 to 3.9 for `pip` installation

  - Run `$ python3 -m pip install --upgrade pip setuptools wheel` to install the latest versions of base utilities.
  - Run `$ python3 -m pip install scancode-toolkit` to install the latest version of ScanCode.

- The steps to uninstall scancode-toolkit:

  - Run `$ python3 -m pip uninstall scancode-toolkit`






 
 

  





