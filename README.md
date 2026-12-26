# Sicheng (Tony) Yang

**Backend & Platform Engineer** · Irvine, California

I build Java services and developer tools for teams running APIs and event-driven systems on AWS.

[Portfolio](https://tonyyang972.com) · [LinkedIn](https://www.linkedin.com/in/syang972/) · [AWS Certified Developer – Associate](https://www.credly.com/badges/60949ad8-07f2-489f-8442-cf50a8a067e9/linked_in_profile)

## Engineering experience

- **API authorization** — Designed OAuth 2.0 permissions by route and HTTP method and tested tenant isolation across regions.
- **Event streaming** — Consolidated two Kafka platform services into one Spring Boot application and used traffic data to identify infrastructure to retire.
- **Cloud operations** — Redesigned how teams issue and renew TLS certificates across AWS regions and checked live certificates during rollout.

## Featured project

### [File Upload Platform](https://github.com/bb3696/file-upload-platform)

I built a Spring Boot API that stores file content in S3 and metadata in DynamoDB. When a new record arrives, a Python Lambda function publishes an SNS notification. Keeping notifications separate lets the API finish the upload without waiting for delivery.

[Storage service](https://github.com/bb3696/file-upload-platform/blob/main/backend/src/main/java/com/tonyyang/fileuploadlookup/service/FileMetadataService.java) · [API tests](https://github.com/bb3696/file-upload-platform/blob/main/backend/src/test/java/com/tonyyang/fileuploadlookup/controller/FileUploadControllerTest.java) · [Notification handler](https://github.com/bb3696/file-upload-platform/blob/main/backend/lambda/notify_on_upload/handler.py) · [Terraform](https://github.com/bb3696/file-upload-platform/tree/main/terraform)
