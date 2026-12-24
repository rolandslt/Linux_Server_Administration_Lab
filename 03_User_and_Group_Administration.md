# Chapter 03 : User and Group Administration

## Objective

This chapter demonstrates how to manage users and groups on an Ubuntu Server. The lab covers creating user accounts, assigning administrative privileges, creating custom groups, configuring directory permissions and verifying user access. These are fundamental tasks performed by Linux system administrators to implement role based access control (RBAC) and maintain secure multi user environments.

## 1. Introduction

Linux is a multi-user operating system. This means multiple users can access the same server, but each user can have different permissions.

User and group administration helps a system administrator control:

- Who can access the server.
- Which files users can read, modify, or execute.
- Which users can perform administrative tasks.
- How users share files and directories securely.

In this chapter, we practise creating users and groups, managing permissions, configuring shared directories, and controlling user accounts.

## 2. Identifying the Current User

Before managing accounts, we first identify the user currently logged in.

**Command:**

```bash
whoami
```

**Result:**

```text
slt16
```

The command displays the username of the current session.

Next, we inspect the user's UID, primary group, and supplementary groups.

**Command:**

```bash
id
```

**Result:**

```text
uid=1000(slt16) gid=1000(slt16) groups=1000(slt16),4(adm),24(cdrom),27(sudo),30(dip),46(plugdev),100(users),101(lxd)
```

**Explanation:**

- UID 1000 identifies the user `slt16`.
- GID 1000 identifies the user's primary group.
- `sudo` is one of the supplementary groups, giving this account administrative privileges.

**Screenshot**
![``](/screenshots/current_user_identification.png)

## 3. Understanding the /etc/passwd File

Linux stores user account information in `/etc/passwd`.

**Command:**

```bash
getent passwd slt16
```

**Result:**

```text
slt16:x:1000:1000:silento:/home/slt16:/bin/bash
```

Each field has a specific meaning:

| Field | Meaning |
|---|---|
| slt16 | Username |
| x | Password information is stored separately |
| 1000 | User ID (UID) |
| 1000 | Primary Group ID (GID) |
| silento | User information/comment |
| /home/slt16 | Home directory |
| /bin/bash | Default login shell |

To view the system's user accounts:

```bash
getent passwd
```

This displays accounts provided by the system's configured account databases. Many entries belong to system services rather than human users.

**Important:** System accounts such as `www-data`, `sshd`, and `systemd-resolve` are used by services. They commonly use `/usr/sbin/nologin` or `/bin/false` to prevent ordinary interactive login.

**Screenshot**
![``](/screenshots/user_account_information.png)

## 4. Understanding the /etc/shadow File

The `/etc/shadow` file stores password-related information, including password hashes and password-aging details.

Its permissions were:

```text
-rw-r----- 1 root shadow 943 Nov 17 03:58 /etc/shadow
```

This means:

- The owner, `root`, can read and modify the file.
- Members of the `shadow` group can read it.
- Other users have no access.

To inspect its permissions:

```bash
ls -l /etc/shadow
```

To inspect password status for a particular account without displaying password hashes:

```bash
sudo passwd -S slt16
```

**Result:**

```text
slt16 P 2026-11-17 0 99999 7 -1
```

`P` indicates that the account has a password set.


## 5. Creating a New User

We created a test account named `labuser`.

**Command:**

```bash
sudo adduser labuser
```

The system requested a password and optional user information. We entered the full name `lab user` during account creation.

To verify the new account:

```bash
id labuser
```

**Result:**

```text
uid=1001(labuser) gid=1001(labuser) groups=1001(labuser),100(users)
```

The new account received:

- UID 1001.
- Primary group `labuser`.
- Supplementary group `users`.

also checked its account information:

```bash
getent passwd labuser
```

**Result:**

```text
labuser:x:1001:1001:lab user,,,:/home/labuser:/bin/bash
```

The account has a home directory at `/home/labuser` and uses Bash as its login shell.

**Screenshot**
![``](/screenshots/creating_the_labuser_account.png)

## 6. Inspecting the User's Home Directory

New users normally receive a home directory containing default configuration files.

checked the directory:

```bash
ls -ld /home/labuser
```

**Result:**

```text
drwxr-x--- 2 labuser labuser 4096 Dec 16 03:49 /home/labuser
```

inspected its contents:

```bash
sudo ls -la /home/labuser
```

The directory contained:

- `.bash_logout`
- `.bashrc`
- `.profile`

These default files come from `/etc/skel`, which provides initial configuration files for newly created user accounts.

**Screenshot**
![``](/screenshots/user_home_directory_and_default_files.png)

## 7. Checking User Sudo Privileges

Not every Linux user should have administrative privileges.

checked whether `labuser` could use sudo:

```bash
sudo -l -U labuser
```

**Result:**

```text
User labuser is not allowed to run sudo on ubuntu-server.
```

also inspected the sudo group:

```bash
getent group sudo
```

**Result:**

```text
sudo:x:27:slt16
```

This confirms that `slt16` is listed in the sudo group, while `labuser` is not.

**Explanation:** A standard user can perform permitted tasks without having administrative access to the entire server. This follows the principle of least privilege.

**Screenshot**
![``](/screenshots/checking_sudo_privileges.png)

## 8. Creating a Group

Groups allow administrators to manage permissions for several users together.

created a group for developers:

```bash
sudo groupadd developers 
```

Then we verified it:

```bash
getent group developers
```

**Result:**

```text
developers:x:1002:
```
## 9. Adding a User to a Group

We added `labuser` to the `developers` group.

**Command:**

```bash
sudo usermod -aG developers labuser
```

verified the membership:

```bash
id labuser
```

**Result:**

```text
uid=1001(labuser) gid=1001(labuser) groups=1001(labuser),100(users),1002(developers)
```

also checked the group:

```bash
getent group developers
```

**Result:**

```text
developers:x:1002:labuser
```

**Important:** The `-aG` options append a supplementary group without removing existing supplementary group memberships. Avoid using `-G` alone when you intend to add just one group.

**Screenshot**
![``](/screenshots/adding_labuser_to_developers.png)

## 10. Creating a Shared Directory

created a directory where members of the developers group could share files.

**Command:**

```bash
sudo mkdir /opt/developers
```

changed its group ownership:

```bash
sudo chown root:developers /opt/developers
```

Then we configured its permissions:

```bash
sudo chmod 775 /opt/developers
```

The resulting permissions were:

```text
drwxrwxr-x 2 root developers ... /opt/developers
```

The permission value `775` means:

- Owner: read, write, execute.
- Group: read, write, execute.
- Others: read and execute.

This allows members of the developers group to create and manage files in the directory.

## 11. Understanding the Setgid Permission

We enabled the setgid permission on the shared directory:

```bash
sudo chmod g+s /opt/developers
```

verified it:

```bash
ls -ld /opt/developers
```

**Result:**

```text
drwxrwsr-x 2 root developers ... /opt/developers
```

The `s` in the group permission position indicates setgid.

**Technical explanation:** When setgid is enabled on a directory, newly created files and subdirectories inherit the directory's group ownership.

**Simple explanation:** Files created inside the shared directory automatically belong to the `developers` group instead of necessarily inheriting the creator's primary group.

Setgid does not automatically make every new file group-writable. The final permissions also depend on the creating program and the user's umask.

## 12. Testing Shared Directory Access

 created a file as `labuser`:

```bash
sudo -u labuser touch /opt/developers/testfile.txt
```

Then inspected it:

```bash
ls -l /opt/developers/
```

**Result:**

```text
-rw-r--r-- 1 labuser developers 0 ... testfile.txt
```

The file inherited the `developers` group.

changed its permissions:

```bash
sudo chmod 664 /opt/developers/testfile.txt
```

The resulting permissions were:

```text
-rw-rw-r-- 1 labuser developers 0 ... testfile.txt
```

wrote content to the file as `labuser`:

```bash
sudo -u labuser bash -c 'echo "First shared file" > /opt/developers/testfile.txt'
```

checked the contents:

```bash
cat /opt/developers/testfile.txt
```

**Result:**

```text
First shared file
```

**Screenshot**
![``](/screenshots/testing_shared_file_creation_and_access.png)

## 13. Testing Access from a User Outside the Group

checked whether `slt16` belonged to the developers group:

```bash
id slt16
```

The output showed that `slt16` was not a member of `developers`.

tested directory access:

```bash
sudo -u slt16 ls -l /opt/developers/
```

The command succeeded because others have read and execute permissions on the directory.

Next, we tested file creation:

```bash
sudo -u slt16 touch /opt/developers/slt16-test.txt
```

**Result:**

```text
Permission denied
```

Also tested whether `slt16` could modify the shared file:

```bash
sudo -u slt16 bash -c 'echo "Unauthorized change" >> /opt/developers/testfile.txt'
```

**Result:**

```text
Permission denied
```

**Explanation:**

- Directory read permission allows listing its contents.
- Directory execute permission allows entering or traversing it.
- Directory write permission is required to create or remove entries.
- File write permission is required to modify the file.

The tests used `sudo -u` to execute commands as the specified account, without using that account's own sudo privileges.

**Screenshot**
![``](/screenshots/testing_access_restrictions.png)

## 14. Changing File Ownership

Linux allows administrators to change file ownership using `chown`.

changed the file's owner:

```bash
sudo chown slt16 /opt/developers/testfile.txt
```

changed its group:

```bash
sudo chown :labuser /opt/developers/testfile.txt
```

Finally,restored the original ownership:

```bash
sudo chown slt16:developers /opt/developers/testfile.txt
```

The final ownership was:

```text
-rw-rw-r-- 1 slt16 developers 18 Dec 16 05:19 testfile.txt
```

**Explanation:**

- `chown username file` changes the owner.
- `chown :groupname file` changes the group.
- `chown username:groupname file` changes both.

**[Screenshot 14: Changing and restoring file ownership]**
![``](/screenshots/changing_and_restoring_file_ownership.png)

## 15. Understanding Umask

Umask controls which permission bits are removed from the default permissions of newly created files and directories.

checked the current umask:

```bash
umask
```

**Result:**

```text
0002
```

also checked its symbolic representation:

```bash
umask -S
```

**Result:**

```text
u=rwx,g=rwx,o=rx
```

For ordinary files, the default permission base is `666`. For directories, it is `777`.

With umask `0002`:

- New files normally receive `664`.
- New directories normally receive `775`.

created a test directory:

```bash
mkdir ~/umask_test
```

created a file inside it:

```bash
touch ~/umask_test/test.txt
```

The observed permissions were:

```text
drwxrwxr-x ... /home/slt16/umask_test
-rw-rw-r-- ... /home/slt16/umask_test/test.txt
```

**Screenshot**
![``](/screenshots/default_umask_permissions.png)

## 16. Testing a More Restrictive Umask

temporarily changed the umask:

```bash
umask 0027
```

verified it:

```bash
umask
```

**Result:**

```text
0027
```

created another directory and file:

```bash
mkdir ~/umask_test_27
touch ~/umask_test_27/secure.txt
```

The observed permissions were:

```text
drwxr-x--- ... /home/slt16/umask_test_27
-rw-r----- ... /home/slt16/umask_test_27/secure.txt
```

This corresponds to:

- Directories: `750`.
- Files: `640`.

Umask `0027` removes more permissions for group and others than `0002`.

restored the original umask:

```bash
umask 0002
```

verified the result:

```bash
umask
```

**Result:**

```text
0002
```

**Screenshot**
![``](/screenshots/restrictive_umask_test_and_restoration.png)

## 17. Managing User Account Information

changed the comment field for `labuser`:

```bash
sudo usermod -c "Linux Lab User" labuser
```

verified the change:

```bash
getent passwd labuser
```

**Result:**

```text
labuser:x:1001:1001:Linux Lab User:/home/labuser:/bin/bash
```

The comment field now identifies the account as `Linux Lab User`.

### 17.1 Locking a User Password

locked the password:

```bash
sudo passwd -l labuser
```

checked the status:

```bash
sudo passwd -S labuser
```

**Result:**

```text
labuser L 2026-12-16 0 99999 7 -1
```

`L` means the password is locked.

### 17.2 Unlocking a User Password

unlocked it:

```bash
sudo passwd -u labuser
```

verified:

```bash
sudo passwd -S labuser
```

**Result:**

```text
labuser P 2026-12-16 0 99999 7 -1
```

`P` means a password is set and the password is not locked.

### 17.3 Setting Account Expiration

configured the account to expire on 31 January 2027:

```bash
sudo chage -E 2027-01-31 labuser
```

checked the account aging information:

```bash
sudo chage -l labuser
```

The output showed:

```text
Account expires: Jan 31, 2027
```

then removed the expiration date:

```bash
sudo chage -E -1 labuser
```

The account expiration returned to:

```text
Account expires: never
```

**Important distinction:**

- Password expiration controls when a password must be changed.
- Account expiration controls when the account itself becomes expired.

### 17.4 Changing the Login Shell

changed the user's shell to `/bin/sh`:

```bash
sudo usermod -s /bin/sh labuser
```

verified it:

```bash
getent passwd labuser
```

The account entry ended with `/bin/sh`.

restored Bash:

```bash
sudo usermod -s /bin/bash labuser
```

The final account entry ended with `/bin/bash`.

**Screenshot**
![``](/screenshots/user_account_management.png)

## 18. Deleting a User and Group

After completing the exercises, we checked the user's group membership:

```bash
id labuser
```

inspected the shared directory:

```bash
ls -l /opt/developers/
```

The shared file was owned by `slt16:developers`.

We deleted the test account:

```bash
sudo userdel labuser
```

verified that the account no longer existed:

```bash
getent passwd labuser
```

No output was returned.

Because we did not use `-r`, the user's home directory remained. We inspected it and then removed it:

```bash
sudo rm -r /home/labuser
```

Next,checked the developers group:

```bash
getent group developers
```

The group still existed, but had no members:

```text
developers:x:1002:
```

deleted the group:

```bash
sudo groupdel developers
```

verified that it no longer existed:

```bash
getent group developers
```

No output was returned.

Finally,checked the main administrator account:

```bash
id slt16
```

**Result:**

```text
uid=1000(slt16) gid=1000(slt16) groups=1000(slt16),4(adm),24(cdrom),27(sudo),30(dip),46(plugdev),100(users),101(lxd)
```

The main account remained intact and retained its sudo membership.

**Important cleanup note:** The `/opt/developers` directory and its test file were not deleted during this exercise. Their ownership should be inspected and corrected or the exercise directory removed after deciding whether it is still needed. Deleting a group does not automatically delete files associated with its former GID.

**Screenshot**
![``](/screenshots/user_and_group_deletion_and_final_verification.png)


### Technical takeaway

Linux user and group administration is based on identity, ownership, and permissions. Administrators should grant only the access users need

### Non-technical takeaway

A Linux administrator manages who can enter the system, what each person can access, and which people are allowed to make important changes. Groups make it easier to manage shared access without giving every user full control of the server.
