## Introduction
The `.env.*` files contain sensitive information such as Database passwords or so, they can't then just be pushed to the repo.  
Instead we developed a little script which encrypts these files, using `gpg` keys, and creates an archive that can be shared with other developers.  
Finally, each developer can download the archive and decrypt his dedicated env file with his private key.  
 ## Encrypt `.env.<mode>`
> we assume that you have already cloned the repo and that you are at the repo's root

> Note: a `--help` option is planned, see [#37](https://github.com/iScsc/iscsc.fr/issues/37)

#### Keyring
First, you should have every developer's public key in your `gpg` keyring. You can print it with `gpg --list-keys`.  
If that's not the case, or you don't even have `gpg` or know what it is, consider reading [this tutorial](https://www.linuxbabe.com/security/a-practical-guide-to-gpg-part-1-generate-your-keypair) first.

> Note: a `--check-keyring` option is planned, see [#37](https://github.com/iScsc/iscsc.fr/issues/37)

#### List users
The script can read from a file containing a list of the user ids you want to share the `.env.<mode>` with, consider creating it following this example:
```txt
user1
user_name
another user
```
These user ids must match the one that `gpg --list-keys` prints.  
:warning: multi-words user ids **must** be specified in the file, they won't work as command line options :warning:   
:no_entry_sign:  You **must not** rely on a `user.txt` that someone else gave you!! the `.env.*` contains sensible information, take great care who you share it with :exclamation: :warning: 

#### Encrypt `.env.<mode>` and create the archive
Now that the previous steps are fulfilled, you can run:
```shell
USER_FILE=users.txt ./scripts/gpg-share.sh .env.<mode>
```
> be carefull, the `USER_FILE` environment variable, once set, will override the arguments given to `gpg-share.sh`!! thus, the above line is equivalent to `USER_FILE=users.txt ./scripts/gpg-share.sh .env.<mode> foo bar baz amtoine Tullot`

> Note that the `USER_FILE` environment variable is **optional** but recommended, a more user friendly `-U` option is planned, see  [#37](https://github.com/iScsc/iscsc.fr/issues/37)

It will search the users' public key in your keyring, encrypt the `.env.<mode>` with and write it to a temporary folder, and finally create a `keys-<software version>.tar` at the root of the repo.

#### Share the archive
You can now share the archive `keys-<software version>.tar` with the developers by your preferred channel, but a good practice remains to always share it privately (Discord or Slack channel, email,...), avoid pushing it to the repo even if it's encrypted!

## Decrypt `.env.<mode>`
> we assume that you have already downloaded the archive...

You can just extract the encrypted files from the archive with
```
tar xvf keys-<software version>.tar
```
And decrypt **your** `.env.<mode>` with
```
gpg --decrypt --armor .env.<mode>.<your user id>.asc > .env.<mode>
```
Just move your `.env.<mode>` at the root of the repo and everything is good!

> Do not forget to delete other `.env.<mode>.<user id>.asc` and the archive once you've finished
