# John The Ripper

- Jumbo John newer version
- https://github.com/danielmiessler/SecLists
- john [options] [file path]
  1. john: Invokes the John the Ripper program
  2. [options]: Specifies the options you want to use
  3. [file path]: The file containing the hash you’re trying to crack; if it’s in the same directory, you won’t need to name a path, just the file.
 - john --wordlist=[path to wordlist] [path to file]
 - john --format=[format] --wordlist=[path to wordlist] [path to file]
 - Suppose if we dont know the hashing algorithm of a particular hash, then use the hashid library of python to get the hasing algorithm of it then use the john
 - In Windows, SAM (Security Account Manager) is used to store user account information, including usernames and hashed passwords. You can acquire NTHash/NTLM hashes by dumping the SAM database on a Windows machine, using a tool like Mimikatz, or using the Active Directory database: NTDS.dit
 - unshadow [path to passwd] [path to shadow]
  1. unshadow: Invokes the unshadow tool
  2. [path to passwd]: The file that contains the copy of the /etc/passwd file you’ve taken from the lab machine
  3. [path to shadow]: The file that contains the copy of the /etc/shadow file you’ve taken from the lab machine
- john --single --format=raw-sha256 hashes.txt
--------
**A Note on File Formats in Single Crack Mode:

If you’re cracking hashes in single crack mode, you need to change the file format that you’re feeding John for it to understand what data to create a wordlist from. You do this by prepending the hash with the username that the hash belongs to, so according to the above example, we would change the file hashes.txt

From 1efee03cdcb96d90ad48ccc7b8666033

To mike:1efee03cdcb96d90ad48ccc7b8666033**

- How to create Custom Rules
- Custom rules are defined in the john.conf file. This file can be found in /opt/john/john.conf on the TryHackMe Attackbox. It is usually located in /etc/john/john.conf if you have installed John using a package manager or built from source with make
- cAz"[0-9] [!£$%@]"

  1. c: Capitalises the first letter
  2. Az: Appends to the end of the word
  3. [0-9]: A number in the range 0-9
  4. [!£$%@]: The password is followed by one of these symbols

 - Zip2John
 - Similarly to the unshadow tool we used previously, we will use the zip2john tool to convert the Zip file into a hash format that John can understand and hopefully crack. The primary usage is like this:

- **zip2john [options] [zip file] > [output file]**

  1. [options]: Allows you to pass specific checksum options to zip2john; this shouldn’t often be necessary
  2. [zip file]: The path to the Zip file you wish to get the hash of
  3. >: This redirects the output from this command to another file
  4. [output file]: This is the file that will store the output
 
- zip2john zipfile.zip > zip_hash.txt
- Rar2John
- Almost identical to the zip2john tool, we will use the rar2john tool to convert the RAR file into a hash format that John can understand. The basic syntax is as follows:

- **rar2john [rar file] > [output file]**

  1. rar2john: Invokes the rar2john tool
  2. [rar file]: The path to the RAR file you wish to get the hash of
  3. >: This redirects the output of this command to another file
  4. [output file]: This is the file that will store the output from the command

- SSH2John
- **ssh2john [id_rsa private key file] > [output file]**
  1. [id_rsa private key file]: The path to the id_rsa file you wish to get the hash of
  2. >: This is the output director. We’re using it to redirect the output from this command to another file.
  3. [output file]: This is the file that will store the output from
