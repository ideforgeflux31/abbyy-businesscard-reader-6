<h1 align="center">Abbyy Businesscard Reader 6 - OCR Contact Capture Utility on Windows 10/11</h1>

<p align="center"><i>Abbyy Businesscard Reader 6 is a desktop application that turns photographed or scanned business cards into structured contact records. It is made by ABBYY and is typically used by salespeople, recruiters and anyone who comes home from a conference with a pocket full of cards.</i></p>

<p align="center"><img src="https://img.shields.io/badge/Status-Working-3fb950?style=flat" alt="Status Working">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-2563eb?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-8957e5?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-166534?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-v1.0-0a65c2?style=flat" alt="Release v1.0"></p>

<p align="center"><img src="./assets/cover.png" alt="Abbyy Businesscard Reader 6 on Windows, reference page banner" width="100%"></p>

<p align="center">
  <a href="https://ideforgeflux31.github.io/abbyy-businesscard-reader-6/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About Abbyy Businesscard Reader 6

Abbyy Businesscard Reader 6 is a Windows application in the business card scanning and contact recognition category, published by ABBYY. What separates it from a plain OCR tool is that it does not just read text off a card; it understands which string is a name, which is a job title, which is a phone number, and it assigns each value to the matching contact field automatically.

The program was built for people whose work generates a steady stream of paper cards: trade shows, client visits, networking events, recruitment fairs. On Windows it sits alongside your mail client and CRM rather than replacing them, acting as the intake step that converts a physical card into a record those systems can accept. Cards can be added one at a time from a scanner or phone photo, or in batches, and everything is held in a local card archive until you export it.

## Requirements

| Spec | Minimum | Recommended |
|------|---------|-------------|
| OS | Windows 10 (64-bit) | Windows 11 (64-bit) |
| CPU | Dual-core 2.0 GHz | Quad-core 2.5 GHz or faster |
| RAM | 2 GB | 4 GB or more |
| Network | Not required for local recognition | Internet connection for CRM and cloud sync |
| Storage | 1 GB free disk space | 2 GB free on an SSD |
| Scanner or camera | Flatbed scanner or phone camera images | Sheet-fed scanner for batch capture |

## What It Does

* Recognizes printed text on business card images and splits it into contact fields such as name, company, job title, phone, email and address.
* Captures cards in batches from a connected scanner or from a folder of photos, processing the queue without manual intervention per card.
* Detects the card edges in a photograph and straightens the image before recognition so that angled shots still read correctly.
* Stores every scanned card in a searchable local archive alongside its original image and the extracted contact record.
* Exports selected contacts or whole folders to CRM systems, address books and spreadsheet formats.
* Flags likely duplicates when the same person is scanned twice and merges the two records into one entry.
* Recognizes cards in multiple languages and scripts, which matters when a single event produces cards from several countries.

## Why It's Useful

A stack of business cards is a file format with no reader. You can look at each card, but you cannot search it, sort it, or mail everyone on it. Typing the details into Outlook by hand takes a few minutes per card and is exactly the kind of task that gets postponed until the cards end up in a drawer. Businesscard Reader 6 collapses that into a scan and a confirmation, so the contacts actually reach the place where you will use them.

The batch side matters more than it sounds. After a two-day conference you may come back with eighty cards, and doing them one at a time in any tool is a lost evening. Feeding them through a scanner and letting the recognition run means the pile is cleared in one sitting, with only the occasional misread field needing a correction.

Duplicate handling solves a quieter problem: the same client met at three events, scanned three times, and now present three times in your CRM. The merge step catches those before they are exported, which keeps the contact database from slowly filling with near-identical entries.

## Getting Started

1. Run the installer, accept the license terms, and let Setup finish; launch the program from the Start menu shortcut when it completes.
2. Open Settings > Recognition and set the card languages you expect to encounter, so that non-Latin scripts are read correctly.
3. Open Settings > Export and choose your default output target, either a CRM connector or a CSV/Excel file in a folder you can find later.
4. Scan your first card with File > Scan Card (or drag a card photo into the main window) and wait for the recognized fields to appear on the right.
5. Check each field against the card image, correct anything the recognition got wrong, and press Save to add the contact to the archive.
6. Select that contact and use Export to confirm the record arrives correctly in your chosen destination.

## Common Tasks

**Clear a stack of cards after an event.** Connect your scanner, choose File > Scan Batch, and feed the cards through. Recognition runs on each image as it arrives, and you review the results in the batch list before saving them all to the archive at once.

**Fix a badly read phone number.** Open the contact from the archive, click the field that is wrong, and retype it while the original card image stays visible on the left for reference. Save the record and the correction carries through to the next export.

**Merge a contact you have scanned before.** Scan the new card as usual; when the duplicate warning appears, choose Merge and pick which record's values to keep for each conflicting field. The archive keeps one entry with the combined history.

**Send a batch of new contacts to your CRM.** Select the cards in the archive list, choose Export > CRM, pick the target connection, and map any fields the CRM names differently. The export runs through the selection and reports how many records were written.

## FAQ

### Does Businesscard Reader 6 work without an internet connection?

Recognition runs locally on the machine, so scanning and field extraction work offline. An internet connection is only needed for CRM connectors, cloud synchronization and license activation.

### Can I import card photos taken with my phone instead of using a scanner?

Yes. Image files can be dragged into the main window or added through File > Add Images, and the program will detect and straighten the card within the photo before recognizing it.

### What happens to the original card images after recognition?

Each image is kept in the local archive next to its contact record so you can compare the recognized fields against the source at any time. Deleting a contact removes its associated image as well.

### Can several people share one card archive?

The archive is local to each Windows installation by default. Sharing is done by exporting to a common CRM or address book, or by pointing the archive folder at a synced network location if your setup allows it.

## Notes

ABBYY and Businesscard Reader are trademarks of ABBYY Software Ltd. This page describes the Windows release of the product; feature availability and interface details may differ between builds and editions.