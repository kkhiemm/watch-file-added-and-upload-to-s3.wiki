Welcome to the watch-file-added-and-upload-to-s3 wiki!

Issue with S3
- Use AWS guide (first commit), just throw BadRequest 400, it is not a particular error. If I use 2nd way (second commit), it throw ACL error, so I know how to fix (in Readme)
```
const res = new AWS.S3({
    accessKeyId: "accessKeyId",
    secretAccessKey: "secretAccessKey",
  });
```

- Similar with case `Key: '../camera-transfer-server/tel1.jpeg'`, it just throw BadRequest. Correct way will be
```
  Bucket: 'teltonika-videos',
  Key: '../camera-transfer-server/tel1.jpeg',
  ACL: 'public-read',
  ContentType: 'image/jpeg',
  Body: ReadStream {...
```