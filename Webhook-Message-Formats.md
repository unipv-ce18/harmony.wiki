To allow Harmony to be notified of successful uploads, a webhook (located at `http://apiserver/_webhooks/s3/events`)
is registered with Minio/Amazon S3 to be called on object creation events.

POST requests received by Minio/AWS both have JSON payload but differences in the content require them to be detected
and processed accordingly:
- **Minio** sends raw [bucket events](#minio-creation-event) with authorization header and content mime type;
- **AWS** notifications are delivered through SNS and are encapsulated inside an
  [SNS notification message](#sns-notification), furthermore the endpoint needs to be validated before use.

## SNS Subscription confirmation message

AWS Documentation: [HTTP/HTTPS subscription confirmation JSON format](https://docs.aws.amazon.com/sns/latest/dg/sns-message-and-json-formats.html#http-subscription-confirmation-json)

To confirm the subscription, either visit `SubscribeURL` or pass `Token` to the `ConfirmSubscription` API method
(requires boto3).

> Note: the HTTP header `x-amz-sns-message-type: SubscriptionConfirmation` can be used to identify this message.

```json
{
  "Type": "SubscriptionConfirmation",
  "MessageId": "c98d68e7-e76e-49cd-929e-21caeb0266d4",
  "Token": "<Can be used with ConfirmSubscription API call to confirm the subscription>",
  "TopicArn": "<SNS Topic ARN>",
  "Message": "You have chosen to subscribe to the topic [...]",
  "SubscribeURL": "<URL to visit in order to confirm the subscription>",
  "Timestamp": "2020-10-06T15:26:50.608Z",
  "SignatureVersion": "1",
  "Signature": "<Base64-encoded SHA1withRSA signature>",
  "SigningCertURL" : "https://sns.us-east-1.amazonaws.com/SimpleNotificationService-a86cb10b4e1f29c941702d737128f7b6.pem"
}
```

## SNS Notification

AWS Documentation: [HTTP/HTTPS notification JSON format](https://docs.aws.amazon.com/sns/latest/dg/sns-message-and-json-formats.html#http-notification-json)

The actual JSON [S3 bucket event](#amazon-s3-creation-event) is escaped and provided in the `Message` field.

> Note: the HTTP header `x-amz-sns-message-type: Notification` can be used to identify this message.

```json
{
  "Type": "Notification",
  "MessageId": "136e4e99-de72-5c78-89ac-196f4eeae4c3",
  "TopicArn": "<SNS Topic ARN>",
  "Subject": "Amazon S3 Notification",
  "Message": "<Escaped JSON S3 Event>",
  "Timestamp": "2020-10-06T15:33:44.312Z",
  "SignatureVersion": "1",
  "Signature": "<Base64-encoded SHA1withRSA signature>",
  "SigningCertURL" : "https://sns.us-east-1.amazonaws.com/SimpleNotificationService-a86cb10b4e1f29c941702d737128f7b6.pem",
  "UnsubscribeURL" : "https://sns.us-east-1.amazonaws.com/?Action=Unsubscribe&SubscriptionArn=arn:aws:sns:us-east-1:299635501215:BucketNotification:4f1508f7-dc2a-4ef0-8055-556a9732a91d"
}
```

## Amazon S3 Creation Event

AWS Documentation: [S3 Event message structure](https://docs.aws.amazon.com/AmazonS3/latest/dev/notification-content-structure.html)

The actual `ObjectCreated` event from Amazon S3.

```json
{
  "Records": [
    {
      "eventVersion": "2.1",
      "eventSource": "aws:s3",
      "awsRegion": "us-east-1",
      "eventTime": "2020-10-06T15:44:17.604Z",
      "eventName": "ObjectCreated:Post",
      "userIdentity": {
         "principalId": "AWS:R4ND0MSTR1NGH3RE"
      },
      "requestParameters": {
         "sourceIPAddress": "1.2.3.4"
      },
      "responseElements": {
        "x-amz-request-id": "9798BF7AA09BEF52",
        "x-amz-id-2": "W5aE2PBkwZ119I7f5HnzrXakr/uzwG/8iQQq6T0ynfUCXUv9wwFURnzuHioTbpugdnB0wsfh5VHEpBcfImavoJddRhpIE5vy"
      },
      "s3": {
        "s3SchemaVersion": "1.0",
        "configurationId": "NotifyCreated",
        "bucket": {
          "name": "hy-lossless-songs",
          "ownerIdentity": {
            "principalId": "BL4BL4S0M3TH1NG"
          },
          "arn": "arn:aws:s3:::hy-lossless-songs"
        },
        "object": {
          "key": "5f7c90aba007a89afa119a67",
          "size": 26888153,
          "eTag": "e7b0e8681383e44ce6ba27ee0cb39c49",
          "sequencer": "005F7C90AD26A377AC"
        }
      }
    }
  ]
}
```

### Minio Creation Event

An `ObjectCreated` event from Minio, follows the S3 event format with subtle differences.

```json
{
  "EventName": "s3:ObjectCreated:Post",
  "Key": "lossless-songs/5f7c968cb15f4103ef448b6a",
  "Records": [
    {
      "eventVersion": "2.0",
      "eventSource": "minio:s3",
      "awsRegion": "",
      "eventTime": "2020-10-06T16:08:47.245Z",
      "eventName": "s3:ObjectCreated:Post",
      "userIdentity": {
        "principalId": ""
      },
      "requestParameters": {
        "accessKey": "",
        "region": "",
        "sourceIPAddress": "172.18.0.1"
      },
      "responseElements": {
        "x-amz-request-id": "163B72FD475567BC",
        "x-minio-deployment-id": "b2809eda-472c-46bf-abe3-f6f62ffe9bfa",
        "x-minio-origin-endpoint": "http://172.18.0.4:9000"
      },
      "s3": {
        "s3SchemaVersion": "1.0",
        "configurationId": "Config",
        "bucket": {
          "name": "lossless-songs",
          "ownerIdentity": {
            "principalId": ""
          },
          "arn": "arn:aws:s3:::lossless-songs"
        },
        "object": {
          "key": "5f7c968cb15f4103ef448b6a",
          "size": 26888153,
          "eTag": "e7b0e8681383e44ce6ba27ee0cb39c49",
          "contentType": "audio/flac",
          "userMetadata": {
            "content-type": "audio/flac"
          },
          "sequencer":"163B72FDE46E41CC"
        }
      },
      "source": {
        "host": "172.18.0.1",
        "port": "",
        "userAgent": "Mozilla/5.0 (Windows NT 10.0; rv:78.0) Gecko/20100101 Firefox/78.0"
      }
    }
  ]
}
```
