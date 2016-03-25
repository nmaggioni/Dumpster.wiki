The API supports the following parameters:

| Parameter name | Required | Description |
| --- | --- | --- |
| **Base URL** | - | *Dumpster*'s root plus `/api/upload`. For example: `http://localhost:9980/api/upload` |
| token | yes | Your YubiKey's OTP. ***Required only if authentication is enabled.***|
| md5 | no | MD5 checksum of the file that you're uploading; if given, *Dumpster* will check its copy of the file against it. Direct pipe from `md5sum` is supported. |
| del | no | Time to file deletion; if given, the uploaded file will be deleted at the specified time/date. The allowed formats are (where `?` is a number): `??s` for seconds from now, `??m` for minutes from now, `??h` for hours from now, `??d` for days from now, `??D??M????Y` for a specified date (at midnight), and `??D??M????Y??h??m` for specified date and time. If the specified time exceeds the maximum setting, the maximum value will be used. |
| json | no | If present, makes Dumpster return a JSON object instead of plain text, where the key _downloadUrl_ will have the download link as value. |

> The order of the parameters is irrelevant. Placing the token as the last one may however be advisable: that way the YubiKey itself will send the command by issuing the newline.


Here's a cURL usage example:
```bash
curl --progress-bar -F "file=@/path/to/my_file.pdf" "http://localhost:9980/api/upload?token=YUBIKEYOTP" | tee /dev/null
```

> The trailing `tee /dev/null` is needed to show the progress bar. You may as well replace it with `grep -v '^$'` or any other output redirection.

Here's another example, this time using [HTTPie][1] and giving the MD5 sum of the file as well as an expiration date of 3 days:
```bash
http -f POST "http://localhost:9980/api/upload?md5=CHECKSUM&del=3d&token=YUBIKEYOTP" file@~/path/to/my_file.pdf
```

*Dumpster*'s answer will span across headers and body: if the upload succeeded you'll receive the link to download the file in the body of the reply, if something went wrong the reason will be printed in it instead. The headers description follows:

###### Dumpster-Checksum

| Value | Meaning |
| --- | --- |
| `OK` | The checksum has been verified correctly. |
| `BAD` | The checksum verification failed; the uploaded file is probably corrupted. |
| `NONE` | No checksum has been given. |

###### Dumpster-Deletion-Date

| Value | Meaning |
| --- | --- |
| `OK` | The given deletion date for the file was valid and has been accepted. |
| `MAX` | The given deletion date for the file was too large; it has been cut down to the [maximum allowed value][2]. |
| `NONE` | No file deletion date has been given. The [default one][2] has been applied. |

[1]: https://github.com/jkbrzt/httpie
[2]: https://github.com/nmaggioni/Dumpster/wiki/Configuration