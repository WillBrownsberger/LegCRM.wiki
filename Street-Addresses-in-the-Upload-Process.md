This tip applies at the field mapping step in the upload process.

LegCRM stores street addresses as a single field -- "123A Main Street NE, Apt. 6".  If the file you are uploading does the same, you can just map that column to the `Street Address` field bucket.

However, sometimes when you upload data, the data may break out the components separately.  In this case, you can use the `Street Address parts` group of field buckets.

In general:
* Map the street number to `Part 1`.
* Map a street number suffix to `Part 2` -- Street number, '123' in Part 1 will be joined to suffix 'A' in Part 2 with no space when the address is composed.
* Use parts 3 through 6 for the street name and type and any directionals -- 'Main', 'Street', 'NE'.
* `Part 7` for an apartment designator "Apt." or "Unit" -- a comma will be inserted before this component.
* `Part 8` is for the apartment or unit number.

You do not need to map fields to all the buckets in the `Street Address parts` group of field buckets.
![image](https://user-images.githubusercontent.com/8239967/174625377-d20a5dbb-f88b-4530-9bc0-fd97dd5c89b5.png)

*NOTE:  The batch upload process does not apply US Postal Service address standardization.  However, if a USPS API key is configured on installation, addresses entered individually for constituents will be standardized.*
