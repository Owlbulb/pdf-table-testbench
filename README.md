# PDF Table Testbench — free sample

A small reproducible fixture for testing PDF table extraction. The sample contains a synthetic PDF with horizontal rules but no vertical dividers, expected JSON, an example output and a local Python comparison utility.

Download [the free sample ZIP](pdf-tables-sample-0.2.zip) and unpack it. Python 3.12 was used for the original tests. Run the following from the extracted directory:

```sh
python verify.py json --actual example.json --case horizontal_only
```

This checks the example data format. To compare real extraction using the optional pdfplumber reader, follow the sample README. The checker runs locally and does not upload documents.

For the full set of eight original synthetic fixtures and technical guide, see [PDF Table Testbench](https://pdftabletestbench.owlbulb.com/). The full kit is a separate paid download (US$9 once). The sample is not an extraction engine, OCR system or guarantee of accuracy for arbitrary documents.

## Licence

The unchanged ZIP includes its own sample licence; it may be shared unchanged at no charge with the notice intact. Keep adaptations internal. The paid kit is not included. See the [licence notice](LICENCE.md).
