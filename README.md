Linux Users and Sudo Management

1. What I Did

I performed a Linux user and sudo management practical using Kali Linux in Oracle VirtualBox.

In this practical, I:

- Created two Linux users named "limiteduser" and "normaluser".
- Created a group named "labadmins".
- Added "limiteduser" to the "labadmins" group.
- Configured limited sudo permissions using the sudoers file.
- Used "visudo" to validate the sudoers configuration.
- Tested the limited user's sudo permissions.
- Verified that the limited user could execute only the permitted administrative command.
- Tested the normal user and confirmed that sudo access was denied.

2. How to See the Results

Open the Kali Linux terminal and run the following commands.

Check created users:

id limiteduser
id normaluser

Check group membership:

getent group labadmins

Check sudoers configuration:

sudo visudo -c

Check limited user's sudo permissions:

sudo -l -U limiteduser

Check normal user's sudo permissions:

sudo -l -U normaluser

These commands display the users, group membership and assigned sudo permissions.

3. What I Learnt

Through this practical, I learnt:

- How to create and manage Linux users.
- How to create groups and add users to groups.
- How Linux sudo permissions work.
- How to provide limited administrative permissions.
- How to configure the sudoers file using "visudo".
- How to verify sudoers configuration.
- Why normal users should not have unnecessary administrator privileges.
- The importance of the Principle of Least Privilege in Linux security.

4. Tools Used

- Oracle VirtualBox
- Kali Linux
- Linux Terminal
- sudo
- visudo

5. Conclusion

I successfully completed the Linux Users and Sudo practical.

This task helped me understand Linux user management, group permissions, restricted sudo access and basic Linux security administration.

6. Screenshots

Screenshots showing user creation, group membership, sudoers configuration, permission testing and final verification are included in the "screenshots" folder.
