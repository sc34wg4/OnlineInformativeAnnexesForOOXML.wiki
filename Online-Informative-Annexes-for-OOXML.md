# Online informative "annexes" for ISO/IEC 29500 (OOXML)
WG4 Convenor (MURATA Makoto)

## 1. Inroduction

This page provides online informative "annexes" for ISO/IEC 29500. Although they are not real annexes, they provide useful information for understanding ISO/IEC 29500.

Most of these "annexes" are automatically generated from schemas and other data.

## 2. Information on elements, attributes, and OPC parts
### 2.1 Occurrences of Elements
It is not easy to tell which OOXML element appears in which OPC part. Here we provide a csv file for each OPC part, where each line in the CSV files shows an OOXML element name, which is a (namespace name, local name) pair.   We also provide a CSV file, merge.csv, for all OPC parts. Each line in merge.csv shows an element name and an OPC part name.

* [CSV files for OPC parts in Strict](https://github.com/sc34wg4/OnlineInformativeAnnexesForOOXML/files/11620836/ElemOpcStrictCsv.zip)
* [CSV files for OPC parts in Transitional](https://github.com/sc34wg4/OnlineInformativeAnnexesForOOXML/files/11620838/ElemOPCTransitionalCsv.zip)

The above CSV files were generated from OOXML schemas in RELAX NG. Since the RELAX NG schema for each OPC part specifies permissible root elements, it is possible to determine which element can appear in which OPC part, by enumerating reachable elements. The programs are under MIT license, and are available [elemPartProgram.zip](https://1drv.ms/u/s!An5Z79wj5AZBgfBIff3KFpaSkz9B9w).

### 2.2 Elements Directly Containing Text

Here we provide a CSV file for each OPC part, where each line in the CSV files shows an OOXML element name directly containing text. We also provide a CSV file, merge.csv, for all OPC parts. Each line in merge.csv shows an element name and an OPC part name.

* [CSV files for OPC parts in Strict](https://github.com/sc34wg4/OnlineInformativeAnnexesForOOXML/files/11620830/TextOPCStrictCsv.zip)
* [CSV files for OPC parts in Transitional](https://github.com/sc34wg4/OnlineInformativeAnnexesForOOXML/files/11620827/TextOPCTransitionalCsv.zip)

The above CSV files were generated from OOXML schemas in RELAX NG. The programs are under MIT license, and are available [textPartProgram.zip](https://1drv.ms/u/s!An5Z79wj5AZBgfBH9u_3D6s_2Yy08w).