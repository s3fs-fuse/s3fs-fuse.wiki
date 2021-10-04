# Frequently Asked Questions
### At any time, let's continue to update.

#### Q:What do I need to know?
- /usr/bin/s3fs
- /var/log/messages
- an entry in /etc/fstab (optional - ** requires fuse to be fully installed ** issue #115)
- the file $HOME/.passwd-s3fs or /etc/passwd-s3fs (optional)
- the folder specified by use_cache (optional) a local file cache automatically maintained by s3fs, enabled with "use_cache" option, e.g., -o use_cache=/tmp
- the file mime.types
  * This file is used for map of file extensions to Content-types
  * on Fedora /etc/mime.types comes from mailcap, so, you can either (a) create this file yourself or (b) do a yum install mailcap
  * Usually, s3fs tries to detect /etc/mime.types as default regardless of the OS
  * Else s3fs tries to detect /etc/apache2/mime.types if OS is macOS
  * s3fs exits with an error if these files are not exist
  * Alternatively, you can set mime.types file path with mime option without detecting these default files
- stores files natively and transparently in amazon s3; you can access files with other tools, e.g., jets3t

#### Q:Why do I get "Input/output error"?
- Does the bucket exist?
- Are your credentials correct?
- Is your local clock within 15 minutes of Amazon's? (RequestTimeTooSkewed)

#### Q:How do I troubleshoot it?
- tail -f /var/log/messages
- Use the fuse -f switch, e.g., /usr/bin/s3fs -f my_bucket /mnt

#### Q:Its still not working!
- Try updating your version of libcurl: I've used 7.16 and 7.17

#### Q: when I mount a bucket only the current user can see it; other users cannot; how do I allow other users to see it?
- A: use 'allow_other'
- /usr/bin/s3fs -o allow_other mybucket /mnt
- or from /etc/fstab: s3fs#mybucket /mnt fuse _netdev,allow_other 0 0

#### Q: How does the local file cache work?
- A: It is unbounded! if you want you can use a cron job (e.g., script in /etc/cron.daily) to periodically purge "~/.s3fs"... due to the reference nature of posix file systems a periodic purge will *not* interfere with the normal operation of s3fs local file cache...!

#### Q: When are the contents of a file guaranteed to be stored on S3?
- A: s3fs will upload contents of a file when the "close" is called from userspace, which in turn provokes "s3fs_flush" to be called. "s3fs_flush" is a synchronous call, which means that after "close" returns in userspace, all modified data has been uploaded to S3 (except on errors, of course). If you want to make sure data has been updated in S3 before closing the file, call "fsync" from userspace, which will trigger s3fs' "s3fs_fsync", uploading all modified file contents to S3 synchronously.

#### Q: s3fs uses x-amz-meta custom meta headers... will s3fs clobber any existing x-amz-meta custom header headers?
- A: No!

#### Q: I have 'Check bucket failed' errors when trying to mount an S3-like storage, what now ?
- A: try using the use_path_request_style option.

#### Q: Could not connect at booting
- A: Try to add “_netdev” option to s3fs entry in fstab, it waits mounting until network up.
- A: Start netfs service on your instance, it loads fuse module to system(by modprobe).

#### Q: Could upload custom metadata?
- A: You can use ahbe_conf option, and you specify ahbe_conf file for it. please see man page for s3fs.

#### Q: No permission for directories and files
- A: s3fs supports files and directories which are uploaded by other S3 tools(ex. s3cmd/s3 console).
Those tools upload the object to S3 without x-amz-meta-*(mode,mtime,uid,gid) HTTP headers.
s3fs uses these meta http headers for looking like filesystems, but s3fs can not know the meta data for file because there is no meta data.
Thus s3fs displays "d---------" and "---------" for those file(directory) permission.
There are several ways to solve.
One is that you can give permission to files and directories by chmod command, or can set x-amz-meta-* headers for files by other tools.
Alternatively, you can use umask, gid and uid option for s3fs.
- A: you can use complement_stat option. It gives the file/directory the permissions as appropriate as possible.

#### Q: Could not mount at booting on Ubuntu
- A: Please use the entry for s3fs in fstab is following format.  
\<bucket name\>  \<mount point\>  fuse.s3fs  _netdev,<s3fs options...>  0  0

#### Q: HTTPS connecting failed if bucket name includes dot (.)
- A: After s3fs version 1.82, s3fs connect S3 server with HTTPS(https://s3.amazonaws.com).  
s3fs uses your bucket name and tries to connect to "**https://<your bucket name>.s3.amazonaws.com**" by default.  
If your bucket name includes dot (_e.g. "xxx.yyy"_), the destination host name(FQDN) will eventually be "**xxx.yyy.s3.amazonaws.com**".  
Because the SSL certificate subject name of the S3 API is wildcard "**\*.s3.amazonaws.com**", and it supports only **single-level labels**, then you catch an error when connecting S3 server.  
_error message from curl example: "SSL: certificate subject name (*.s3.amazonaws.com) does not match target host name 'xxx.yyy.s3.amazonaws.com'"_  
In this case you can specify **use_path_request_style** option, and if your bucket's region is not us-east-1 region, you need to specify **endpoint**(_e.g. endpoint=us-west-2_) option, too.

#### Q: How and where do I get my S3 Access key?
- A: You can see following [Managing Access Keys for IAM Users](http://docs.aws.amazon.com/IAM/latest/UserGuide/id_credentials_access-keys.html) document in AWS. For distributed storage other than AWS S3, refer to each document.

#### Q: Could not access files/directories by Permission denied
- A: About troubles which receive Permission denied if you access the files and directories under the mount point mounted by s3fs.  
Although there are several causes, this error is displayed because the file/directory does not have read/write/execute permission.  
s3fs expects that permissions are set for each object on S3.  
This permission is set on the object's header as x-amz-meta-mode, x-amz-meta-mtime, x-amz-meta-uid, x-amz-meta-gid.  
In the case where the objects below the bucket to be mounted are created by s3fs, these permissions are set on the object and no error occurs.  
However, objects created with the AWS console, s3cmd or other tools are not set with these permissions.  
Therefore, when you access such an object, it becomes permission denied.  
To solve permission denied error, you can use umask/uid/gid/mp_umask and give appropriate permissions and mount the bucket.  
After updating the file / directory with s3fs, since the permission is set for the object, it will not receive an error for that object even if you do not use these options after that.  
- A: Another common issue which causes this problem is that s3fs by default only lets the user who created the mount to view the directory. To fix this problem see this related question: [**Q: when I mount a bucket only the current user can see it; other users cannot; how do I allow other users to see it?**](#q-when-i-mount-a-bucket-only-the-current-user-can-see-it-other-users-cannot-how-do-i-allow-other-users-to-see-it)

#### Q: Why does my CPU spike at certain times of the day?
- A: `updatedb` (and `located`) scans your mount points at certain times of the day.  If you have lots of files to index, this will take a lot of CPU.  Solution: Add your mount point to PRUNEPATHS in `/etc/updatedb.conf` so updatedb does not include this when it scans

#### Q: Why does my AWS S3 bill cost a lot more than the storage fee?
- A: ListBucket and HeadObject API calls were being made `updatedb` (and `located`).  Solution: Add your mount point to PRUNEPATHS in `/etc/updatedb.conf` so updatedb does not include this when it scans

#### Q: Could not mount with specifying the path under Bucket
- A: s3fs can specify the path below Bucket and mount that path.  
However, in rare cases it fails to specify a path and mount it.  
In order to mount by specifying a path, the path must be a directory object that s3fs can recognize.  
When a directory object is created in the bucket by a tool other than s3fs, it may not be recognized as a directory by s3fs.  
_(The directory object should be `path/` name for recognized for s3fs.)_   
As a workaround, first you mount only bucket to mount point by s3fs, and you create a desired path as directory or update the directory information by chmod/chown etc.  
After that, you umount it, and you mount the directory(specified the bucket and the path) to mount point.  
And if the path can be recognized by s3fs as a directory object, it can be mounted.  
When mounting, you also need to specify the endpoint correctly.  
If you get an `AuthorizationHeaderMalformed` error, you need to specify the correct end-point with the `endpoint` option.  

#### Q: Becomes unstable using updatedb(kicked OOM Killer)
- A: If you are using updatedb, you may have to exclude the s3fs mount point in /etc/updatedb.conf.  
If you are mounting a bucket which has a lot of files, updatedb's behavior can make your system unstable.  
Then you should edit /etc/updatedb.conf and set PRUNEFS and PRUNEPATHS to avoid this problem.  
If you are using the s3fs use_cache option, you may also need to specify a cache directory.  
Please set properly while checking the system status.  

