Scancode is a parametric agent which can provide information regarding license, copyright, Email, and URL information separately or all together. 

![image](https://user-images.githubusercontent.com/43489890/128523831-742882a8-6a91-497b-a91a-a997c885b67d.png)

When a user uploads a file, Scheduler passes a single file and takes the result for license/copyright/author from the scancode command line call. These results are stored in the FOSSology database depending upon the kind of result.

*  Licenses are stored in the license_file table based on the agentId, pfileId, and rf_fk.
*  New licenses are inserted into the license_ref table.
*  Highlight table is used to save highlight info.
*  There are scancode_copyright and scancode_author tables to save scancode findings for copyright and Author respectively. Also, both have event tables to store scanner deactivated statements.

These data are rendered on UI in respective fields:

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

A video demonstrating the steps on UI: https://www.youtube.com/watch?v=QJ6myDUbkwI
