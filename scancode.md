- Using Ninka wrapper written in cpp to wrap scancode around fossology.
- Installing ScanCode via pip and using as a command-line tool to detect licenses, copyrights both in source code and binary files.

- Changes done in the fossology database:
  - Added four new tables
  - `scancode_copyright`: stores copyright statement scanned by scancode-toolkit
  - `scancode_author`: stores copyright author,email,URL scanned by scancode-toolkit
  - `scancode_copyright_event`: stores copyright statement deactivated by the user
  - `scancode_author_event`: stores copyright author,email,URL deactivated by the user

- changes done on UI:
  - Added scancode as a parametric agent

    ![image](https://user-images.githubusercontent.com/43489890/128523831-742882a8-6a91-497b-a91a-a997c885b67d.png)
 
  - Added scancode in license browser

    ![image](https://user-images.githubusercontent.com/43489890/128524232-090b61ce-490b-4ba8-b750-7bfd4b9515e5.png)

  - file view for license 

    ![image](https://user-images.githubusercontent.com/43489890/128524590-53e43b09-a0ce-42d4-b68a-a9c9e7337ca6.png)

  - Copyright bulk view

    ![image](https://user-images.githubusercontent.com/43489890/128524880-45547dcc-106d-42e0-861f-79f0b87d9ad0.png)

  - Email/URL/Author bulk view

    ![image](https://user-images.githubusercontent.com/43489890/128525206-303aa570-0a44-481a-933d-0f76a924ada3.png)

  - copyright single file view
 
    ![image](https://user-images.githubusercontent.com/43489890/128525450-823cb24c-4930-4d92-b1bf-6d660dc1e4eb.png)

- List of tasks:

  | category | task | status |
  |----------|------|--------|
  |template|Using scancode custom template| &#9745; |
  |license| license info scanned by scancode | &#9745; |
  |license DB|Reusing existing license in the fossology database| &#9745;|
  |license DB|Inserting new license in the fossology database| &#9745; |
  |license UI|Highlighting license relevance text| &#9745; |
  |license DB|Inserting new license key,full name, ref_url| &#9745; | 
  |license DB|Inserting license text for new license in fossology| &#9744; |
  |license report|Including scancode in report| &#9745;|
  |copyright|Creating new tables for copyright and author both on UI and DB| &#9745; |
  |copyright|copyright and author info scanned by scancode| &#9745; |
  |copyright|email and URL info scanned by scancode| &#9744; |
  |copyright DB|Populated newly created scancode database table| &#9745; |
  |copyright UI|copyright bulk view has scancode table populated| &#9745; |
  |copyright UI|Email/URL/Author bulk view has scancode table populated| &#9745; |
  |copyright UI|
  |copyright UI|Highlight working for copyright| &#9744;|



- How to test these changes:






 
 

  





