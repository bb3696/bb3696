# Sicheng (Tony) Yang

**Backend & Platform Engineer** · Irvine, California

I build Java services and developer tools for teams running APIs and event-driven systems on AWS.

[Portfolio](https://tonyyang972.com) · [LinkedIn](https://www.linkedin.com/in/syang972/) · [AWS Certified Developer – Associate](https://www.credly.com/badges/60949ad8-07f2-489f-8442-cf50a8a067e9/linked_in_profile)

## Engineering experience

- **API authorization** — Designed OAuth 2.0 permissions by route and HTTP method and tested tenant isolation across regions.
- **Event streaming** — Consolidated two Kafka platform services into one Spring Boot application and used traffic data to identify infrastructure to retire.
- **Cloud operations** — Redesigned how teams issue and renew TLS certificates across AWS regions and checked live certificates during rollout.

## Live projects

| Project | What you can try | Engineering focus |
| --- | --- | --- |
| [Riverline Poker](https://poker.tonyyang972.com/) | Play a hand with virtual chips, then review your decisions. | TypeScript, React, local hand history and AI opponents |
| [Industrial Horizon Worlds](https://industry.tonyyang972.com/) | Route grain from a farm to a mill and see how transport delays affect production. | Browser-based economic simulation, freight routing and a 3D map |
| [Gallery · 浮光画廊](https://gallery.tonyyang972.com/) | Browse AI artwork by series, save favorites and share individual works. | Sharp image processing, lazy-loaded thumbnails and CloudFront delivery |

## Backend source code

### [File Upload Platform](https://github.com/bb3696/file-upload-platform)

This Spring Boot API stores files in S3 and metadata in DynamoDB. A Python Lambda function handles new records from DynamoDB Streams and publishes notifications to SNS.

[Storage service](https://github.com/bb3696/file-upload-platform/blob/main/backend/src/main/java/com/tonyyang/fileuploadlookup/service/FileMetadataService.java) · [API tests](https://github.com/bb3696/file-upload-platform/blob/main/backend/src/test/java/com/tonyyang/fileuploadlookup/controller/FileUploadControllerTest.java) · [Notification handler](https://github.com/bb3696/file-upload-platform/blob/main/backend/lambda/notify_on_upload/handler.py) · [Terraform](https://github.com/bb3696/file-upload-platform/tree/main/terraform)
