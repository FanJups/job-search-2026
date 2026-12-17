# Instacar code review

Instacar is a social app for sharing car photos, built by Team Maybach at the 2023 Mercedes-Benz hackathon and explored further afterward. I reviewed local commit `0f67817` of the repository. This was a static review. I did not start the app, run integration tests, or check any live AWS resources or deployments.

The separation between controllers, services, repositories, and DTOs is a good starting point. The upload implementation also sets limits on file count and size, and the API has OpenAPI documentation. The changes below are in priority order.

## 1. Remove and rotate exposed credentials

`AmazonConfig.java` embeds an AWS access key and secret, and `application.properties` contains a literal database password. Treat both as exposed because the repository was made public. Their validity and usage are unknown.

- Deactivate the AWS key if it still exists. Rotate the database password if it is in use, including anywhere it was reused. Check AWS audit and billing records and any available database access logs.
- Remove hard-coded credentials from the source and coordinate cleanup of Git history and published artifacts after rotation. Review the tracked Dockerfile swap file privately and remove it from version control.
- Use the default AWS credential provider chain with an IAM role for deployments and a local AWS profile for development. Give the app access only to the S3 resources it needs. Supply database credentials through environment variables or a secret store, commit a sample configuration with placeholders, and enable secret scanning.

## 2. Authenticate requests and enforce ownership

`InstacarRestController.java` accepts usernames from clients for write operations. Spring Security is commented out in `pom.xml`, and the reviewed source does not show a security filter authenticating those operations.

Resolve the acting user from an authenticated principal. Use that identity in the service to enforce ownership for post changes and to identify who is liking or following. Keep the target user or post as a request parameter. Add tests for anonymous writes, an authenticated user acting on their own content, and an authenticated user attempting to change another user's post.

## 3. Make photo uploads recoverable

The controller saves the post before calling `ImageAWS3ServiceImpl.java` to upload photos. A rejected file or failed upload can leave a post persisted. If an earlier file was uploaded before a later step failed, it can also leave an orphaned S3 object. A database rollback cannot undo an S3 upload.

Validate the complete request first, then coordinate the workflow in one application service. Give each photo a generated object key. Publish the post once the required uploads and metadata writes succeed. Track objects uploaded during a failed attempt and arrange cleanup, including a retry path if cleanup fails. Test a storage failure on the second photo and verify that the post stays out of the feed and the first object is cleaned up.

The current validation relies on the declared content type and allows SVG. For a photo-sharing app, start with the raster formats the product needs, verify the decoded format, and keep the bucket private with controlled access to images.

## 4. Bound feed queries and enforce follow uniqueness

`UserServiceImpl.java` assembles an unbounded feed and looks up photos separately per post. As the feed grows, the response and number of database queries can grow with it. Page posts in a stable order, such as creation time plus ID, then load images for that page in a single batch. Add a test that verifies consistent ordering when two posts share a timestamp.

`FollowServiceImpl.java` checks whether a follow exists before inserting it. Two concurrent requests can both see no existing follow. Add a database uniqueness constraint on the follower and followed-user pair, then make repeated follows safe to retry. Use versioned migrations for schema changes and validate the deployed schema on startup. The current configuration uses Hibernate's automatic schema update.

## 5. Make the API easier to use and debug

Several GET mappings in `InstacarRestController.java` declare that they consume JSON. Remove that requirement from bodyless reads. Validate multipart post metadata explicitly and return consistent status codes for creation, missing records, and conflicts. Keep client-facing errors stable and put internal exception details in server logs. Review `ApiError.java` so internal messages and rejected input are omitted from public error responses.

## 6. Make the build reproducible and add tests around actual behavior

The Dockerfile copies `mvnw` and `.mvn`, both absent from the tracked checkout. Commit a pinned wrapper or build with a pinned Maven image. Use a multi-stage build with a non-root runtime user, run Maven `verify` in CI, and publish only the intended build artifact. The current buildspec selects artifacts with a broad glob.

The test suite has a Spring context smoke test. Keep it and add focused tests for upload validation, storage failure, authorization, duplicate follows, and feed pagination. Use a fake storage client for service tests and a disposable MySQL instance via Testcontainers for persistence behavior. Document how to run the app locally with sample configuration and no production credentials.

## What I would do first

Handle the credential exposure before sharing the repository again. Then deliver one end-to-end flow that proves the core design. An authenticated user can publish a post with valid photos, a failed upload leaves the feed and storage consistent, and another user can retrieve the post from a paginated feed. Document that flow and make it pass in CI from a clean checkout.
