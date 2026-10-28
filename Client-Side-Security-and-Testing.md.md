# Client-side security and testing

The browser is controlled by the user, so client-side validation improves usability but is not a security boundary. Repeat important validation and authorization on the server. Encode URL components, avoid unsafe HTML injection, and do not place secrets in client-side code.

Test happy paths and failure paths: missing file, invalid name, server error, network unavailable, empty response, unauthorized action, and special characters in filenames. Confirm that delete operations require the correct server-side permission even if the UI hides the button.
