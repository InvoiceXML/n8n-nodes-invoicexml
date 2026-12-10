# Changelog

## 0.1.2

- New Detect Type operation: tells whether a file from a binary field is a ZUGFeRD or Factur-X PDF, a CII or UBL e-invoice (XRechnung included) or a regular file, and returns the type, profile and the validator to use.
- The example invoice in the Create operation lists the payee bank account under `paymentDetails.paymentAccounts`, the list that lets an invoice carry several accounts. The first account is the main one and feeds the payment QR code.

## 0.1.1

- Published from GitHub Actions with an npm provenance statement.

## 0.1.0

- First release: the InvoiceXML node with the Create, Validate, Convert, Extract Data and Render as PDF operations, and the InvoiceXML API credential.
