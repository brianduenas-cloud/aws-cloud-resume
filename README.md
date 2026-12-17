# AWS Cloud Resume Challenge

First milestone — a responsive English résumé that opens directly in a browser. Only index.html is needed. No AWS resources have been provisioned for this version.

## Local review

1. Open index.html in Safari or Chrome.
2. Resize the window to a phone width. Read the heading and check both external links.
3. Use Tab and Enter to expand the architecture question. Try print preview.
4. Disconnect from the network and refresh the local file. All résumé text should remain available.

## Next milestone

Serve index.html through CloudFront using a private S3 REST origin with Origin Access Control. Verify that HTTPS returns the résumé and anonymous direct access to the S3 object fails. Record test results before claiming a live deployment.

The visitor counter will be a separate feature. Count page loads, not unique people. Test concurrent updates and API failure independently.
