---
name: technical-docs
description: Search and read analog.com technical documents (datasheets, hardware and programming reference manuals, user guides, application notes, anomaly lists) by part number or title words. Use when working on a device, driver or board of Analog Devices. Not for software documentation.
license: MIT
compatibility: Reads raw.githubusercontent.com over the network, with curl and jq, or a git clone of the docling branch.
---

# Technical docs

You must check the datasheets of the devices you work on. The analog.com PDFs
are converted to Markdown (with docling) on the `docling` branch of
analogdevicesinc/doctools. Do not fetch from analog.com directly, its bot
protection blocks it.

    RAW=https://raw.githubusercontent.com/analogdevicesinc/doctools/docling

## Search

`$RAW/index.json` lists every document as
`[path, title, parts, lines, size, lastmod]`:

    curl -s $RAW/index.json | jq -r '.docs[] | "\(.[0])\t\(.[3])\t\(.[1])\t\(.[2] | join(" "))"' \
      | grep -i sc84

Prefer an exact part match and the shortest file name.

## Read

Fetch a document once, then work on it locally:

    curl -s "$RAW/<path>" -o /tmp/doc.md
    grep -n '^#' /tmp/doc.md | head -200                 # outline
    grep -n -i -E -C2 'SYSREF|LMFC' /tmp/doc.md | head -150  # find
    sed -n '120,260p' /tmp/doc.md                        # read lines

Read in chunks of at most ~12000 characters.

A clone of the branch lists the documents without index.json. It fetches
a document the first time it is read, so the whole branch (about 900 MB) is
not downloaded:

    git clone --depth 1 --filter=blob:none --no-checkout -b docling \
      https://github.com/analogdevicesinc/doctools "$docling_dir"
    git -C "$docling_dir" ls-tree -r --name-only @ | grep -i sc84
    git -C "$docling_dir" --no-pager show @:<path> > /tmp/doc.md

## Cite

- PDF: `https://www.analog.com/<path, .md replaced by .pdf>`
- Lines: `https://github.com/analogdevicesinc/doctools/blob/docling/<path>?plain=1#L<from>-L<to>`
