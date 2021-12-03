# BigScience🌸 Datasets Hackathon

Thank you for participating in the BigScience🌸 Datasets hackathon!

## Video demo

Watch the video demo:

[![Watch the video](https://img.youtube.com/vi/AoLlgMze-IQ/mqdefault.jpg)](https://youtu.be/AoLlgMze-IQ)

## Setup
- [Create](https://huggingface.co/join) an account at Hugging Face and [log in](https://huggingface.co/login)
- Request to join the [BigScience Catalogue Data](https://huggingface.co/bigscience-catalogue-data) organization
  - On the organization page, in the upper right, click "Request to join this org"

Install:
- [Git](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git)
- [Git LFS](https://git-lfs.github.com/)

## How-to Guide

### How to add a Collection

By default, collections are added as private community raw datasets in the 🤗 Hub, under the `bigscience-catalogue-data` namespace.

1. Choose an unassigned open issue from [Collections](https://github.com/orgs/bigscience-workshop/projects/2/views/7).

   The issues are sorted by priority depending on their license, size, among other criteria.

   In each Issue page, you can find detailed information of the collection, such as its identifier (UID) and location.

1. Self-assign you to that issue.

   In the Issue page, make a comment containing only the keyword:
   ```
   #self-assign
   ```

1. Check if the dataset already exists in the 🤗 Hub:
   - Search for it in the 🤗 Hub: https://huggingface.co/datasets
   - If it already exists, comment this in the issue page, add the link to the 🤗 Hub dataset and choose another unassigned open issue

1. Create a 🤗 Dataset repository: https://huggingface.co/new-dataset
   - Set Owner: **bigscience-catalogue-data**
   - Set Dataset name: the collection identifier (UID)
   - Select **Private**
   - Create dataset

1. Clone the 🤗 Dataset repository:

   Replace `<collection UID>` with the collection identifier.
   ```shell
   git clone https://huggingface.co/datasets/bigscience-catalogue-data/<collection UID>
   ```

1. Initialize Git LFS in the `<collection UID>` directory:
   ```shell
   cd <collection UID>
   git lfs install
   ```

1. Download the collection to the `<collection UID>` directory.

   Expected formats are:
   - TXT
   - JSON/JSONL
   - CSV
   - HTML/XML
   - WARC

   If you find another format:
   - [Search](https://github.com/bigscience-workshop/data_tooling/issues?q=is%3Aissue+is%3Aopen+label%3A%22data+format%22) (or [create](https://github.com/bigscience-workshop/data_tooling/issues/new?labels=data+format)) an Issue labeled as "data format" to decide whether/how to convert that format. That will be addressed as an optional subsequent step.

   - Make a comment in the "data catalog" collection issue referring the "data format" issue number:

     Replace `<"data format" issue number>` with the corresponding "data format" issue number:
     ```
     This dataset format needs being converted:
     - #<"data format" issue number>
     ```

   Other formats you may find:
   - PDF

1. If you need help:

   - In the issue page, make a comment explaining your problem.

   - Make another comment below, containing only the keyword:
     ```
     #help
     ```

   If you would like to help others: [list of open issues requiring help](https://github.com/bigscience-workshop/data_tooling/issues?q=is%3Aissue+is%3Aopen+label%3A%22data+catalog%22+label%3A%22help+wanted%22+)

1. Compress the files, with `gzip` or `zip`.

   If you are compressing each file separately, please use `gzip`, so that the original extension of the file is preserved in the resulting filename (this will help for file format inference).

1. Commit the files and push:
   ```shell
   git add .
   git commit -m "Add dataset"
   git push
   ```