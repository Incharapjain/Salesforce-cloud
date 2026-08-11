# Salesforce Apex Email Service with Attachment

## Overview

This lab experiment demonstrates how to send an email with a file attachment using Apex code in the Salesforce Developer Console. The email and attachment are created dynamically using the `Messaging` classes.

## Objective

Learn how to create and execute an Apex class for sending emails.
Use the `Messaging.SingleEmailMessage` class to send an email.
Create a text file dynamically using Apex and attach it to the email.
Verify successful email delivery using debug logs and the recipient's inbox.

## Tools Used

Salesforce Developer Console (Execute Anonymous Window)
Apex Programming Language
Gmail

## Apex Code

```apex
public class MailingService {

    public static void sendEmailWithAttachment(
        String recipientEmail,
        String subject,
        String body
    ) {

        // 1. Create the email message object
        Messaging.SingleEmailMessage mail = new Messaging.SingleEmailMessage();

        // 2. Set recipient, subject, and body
        String[] toAddresses = new String[] { recipientEmail };
        mail.setToAddresses(toAddresses);
        mail.setSubject(subject);
        mail.setPlainTextBody(body);

        // 3. Create the attachment dynamically inside code
        Messaging.EmailFileAttachment attachment = new Messaging.EmailFileAttachment();

        // Define file properties
        attachment.setFileName('Generated_Document.txt');
        attachment.setContentType('text/plain');

        // Generate file content and convert to Blob
        String fileContent = 'This text file was generated dynamically inside Apex code.\n';
        fileContent += 'Timestamp: ' + System.now();

        Blob fileBlob = Blob.valueOf(fileContent);
        attachment.setBody(fileBlob);

        // 4. Attach the file to the email
        mail.setFileAttachments(
            new Messaging.EmailFileAttachment[] { attachment }
        );

        // 5. Send the email
        Messaging.SendEmailResult[] results =
            Messaging.sendEmail(
                new Messaging.SingleEmailMessage[] { mail }
            );

        // 6. Verify success
        inspectResults(results);
    }

    private static void inspectResults(
        Messaging.SendEmailResult[] results
    ) {
        for (Messaging.SendEmailResult res : results) {
            if (res.isSuccess()) {
                System.debug('Email sent successfully');
            } else {
                System.debug(
                    'The following errors occurred: ' + res.getErrors()
                );
            }
        }
    }
}
```

## Execute Anonymous Code

```apex
MailingService.sendEmailWithAttachment(
    'incharajain.puttur@gmail.com',
    'Salesforce Apex Report',
    'Please find your generated document attached to this email.'
);
```

## Steps Followed

Opened the Developer Console in Salesforce.
Created the `MailingService` Apex class.
Went to **Debug → Open Execute Anonymous Window**.
Executed the Apex code to send an email with a dynamically generated text file attachment.
Checked the execution log to verify that the email was sent successfully.
Checked the recipient inbox and verified that the email was received with the `Generated_Document.txt` attachment.

## Output

### 1. Debug Log Confirmation

The execution log in the Developer Console showed:

```text
Email sent successfully
```

### 2. Email Received

The recipient inbox received the email with:

**Subject:** Salesforce Apex Report

**Body:**
"Please find your generated document attached to this email."

The email also contained the dynamically generated `Generated_Document.txt` file.

## Screenshots

**Apex code and successful execution in the Salesforce Developer Console**

![Apex Code and Execution](screenshots/apex-code-screenshot.png)

**Test email received in Gmail with the generated attachment**

![Email Received](screenshots/email-screenshot.png)
