# Day 2 – Short Reflection

## Most difficult data-cleaning problem

The most challenging part was normalising Pakistani phone numbers because the same number can appear in different formats, such as local format beginning with `0`, international format beginning with `+92`, or a version containing spaces and hyphens.

A formula must remove formatting characters and interpret the country-code prefix carefully without accidentally changing the actual number. I also added checks so missing and invalid values are identified instead of being treated as valid contacts.

This reinforced the importance of validating data after cleaning: a neatly formatted value is not necessarily a correct phone number.
