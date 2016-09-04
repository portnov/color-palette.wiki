This page describes attributes which are read and saved by default. You can always add any other attributes, but not all supported file formats support saving arbitrary attributes.

# Palette metainformation attributes

| Attribute | Description                    | CREATE XML | .gpl | Scribus XML | Adobe ASE | Adobe ACO |
|-----------|--------------------------------|------------|------|-------------|-----------|-----------|
| Name      | Primary palette name           | RW         | RW   | RW          | -         | -       |
| Author    | Palette author                 | RW         | RW   | -           | -         | -       |
| SourceFormat | Name of file format from which palette was loaded | RW | RW | R |R | R |
| Version   | Version of palette file or format | RW      | RW   | -           | R         | R       |
| Any other |                                   | RW      | RW   | -           | -         | -       |

# Color metainformation attributes

| Attribute | Description                     | CREATE XML | .gpl | Scribus XML | Adobe ASE | Adobe ACO |
|-----------|---------------------------------|------------|------|-------------|-----------|-----------|
| Name      | Primary color name              | RW         | RW   | RW          | RW        | R         |
| Author    | Color author                    | RW         | RW   | -           | -         | -         |
| Spot      | "1" for spot colors             | RW         | RW   | RW          | RW        | -         |
| Global    | ?                               | RW         | RW   | -           | RW        | -         |
| Register  | "1" for registration mark colors | RW        | RW   | RW          | -         | -         |
| Any other |                                 | RW         | RW   | -           | -         | -         |
