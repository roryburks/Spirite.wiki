

## SIF File Format

The SIF File Format is divided into chunks which store all of a particular kind of data.  For example, a Raw Image Data chunk which stores all of the individual images that make up a workspace and a Group Tree chunk which defines the structure of the Group Tree.

#SIFF Header
`[8 Bytes] Header`
  `[4] : "SIFF"`
  `[4] : Version info`
The header is simply "SIFF" then four bytes which designate the version.

#Chunk Header