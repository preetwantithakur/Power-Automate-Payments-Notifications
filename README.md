# Automated Customer Notifications for Incoming Payments

A small working prototype built with Power Query and Power Automate. All customers, accounts and payments are made up.

## The problem

When a payment arrives from abroad, the bank has to inform the customer and ask for documents. Doing this by hand is slow, and mistakes happen easily.

## Why I built it

I worked with a process like this in banking operations, where notifications were first sent by hand. I built the first version of the flow and was responsible for the requirements, testing and rollout. IT then scaled it up. Automation cut the processing time by 70%.

In this project, I rebuilt the process with made-up data, from the raw data to the customer email, with Power Query and Power Automate.

## How it works

### Step 1: Prepare the data with Power Query

I started with a sample of **8 made-up incoming payments** and a list of **10 made-up customers**. Some account numbers had spaces or hyphens, and some had lost the zero at the front.

- **Clean:** I removed the spaces and hyphens and added the missing zeros.
- **Merge:** I matched each payment to a customer by account number.
- **Result:** 6 payments had a customer and an email address. One customer had no email address, and one account was not in the customer list.

The result is one clean payment list, ready for Power Automate.

### Step 2: Send the emails with Power Automate

The flow reads the payments table and goes through the rows one by one.

- **Check:** Is the status "Pending", and is there an email address?
- **Look up:** The flow finds the right rule for the payment type in a second table. The rule says which documents and answers the bank needs.
- **Send:** The customer gets an email with the payment details, the documents needed and the questions.
- **Update:** The flow marks the row "Sent", or "Error" if there is no email address.

## What I tested

I tested the flow with a separate table of 12 made-up payments.

| Test | Result |
|---|---|
| Messy account numbers | Cleaned and matched correctly |
| Account not in the customer list | The payment stays in the list for a manual check |
| Document lookup | For an advance export payment, the email asked for the pro forma invoice |
| Missing email address | No email is sent, and the row is marked "Error" |
| Email service refuses to send | The row stays "Pending" and can be tried again |

## Screenshots

**The flow after a successful run**

![Flow run](Successful%20Test%20Run.png)

**The email to the customer**

![Email to the customer](Sample%20Email.png)

**The payments table after a run**

![Payments table](Updated%20Excel%20Payments.png)

## Data protection

- This project uses only made-up data.
- The account number is used only for matching and does not appear in the email.
- In a real company in the EU, this process would need a GDPR check, limited access to the files and clear deletion dates. Customers should send documents through a secure upload, not by email.

## From prototype to real use

For daily use in a company, IT would connect the flow to the real systems, use a business email service, and set up security and monitoring.

## Next step

**Add an AI step that checks export documents against the payment.** This is an idea and is not built yet.

The customer sends the commercial invoice and the shipping bill. The AI reads both documents and picks out the important details. The flow then compares them with the payment:

| Check | Question |
|---|---|
| Amount and currency | Does the invoice match the payment received? |
| Names | Are the beneficiary and the sender the same as on the invoice? |
| Place of origin | Do the countries in the payment, invoice and shipping bill fit together? |
| Shipping date | When were the goods shipped, according to the shipping bill? |
| First payment | When was the first amount received? Was it an advance payment, before shipping? |
| Time limits | Were the shipping and the payment within the limits set by the country's central bank? |

**The result:** every payment is marked "Match" or "Please check", with the reason. The AI only prepares the check. A person looks at the documents and makes the final decision.

The central bank's time limits would be kept in a separate table, so they can be updated when the rules change.

## Tools

Power Query, Power Automate, Excel, OneDrive, Outlook
