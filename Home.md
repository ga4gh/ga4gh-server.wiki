# Status updates on project
We have an ongoing series of [meetings](https://github.com/ga4gh/server/wiki/Development-Conferences).
  
Please insert regular status updates below this line such that the latest status is at the top. Always include the date!


##  2016, March 23: Milestones presented to the DWG  
The implementation for the reference server presented a set of milestones to the the DWG. The link to the presentation can be found in the meeting invite but the first milestone "Genomic Analysis" will provide get and post functionality for the API in the following areas:
* References
* Reads
* Variants
* Variant Annotations
* Sequence Annotations
* Metadata capabilities for BioSample and Individual
 
It will not include support for the following (these will come with a later milestone)
* RNA
* Genotypes to Penotypes
 
The milestone will also include setting up an externally accessible reference server that will be set up to serve out the 1000 Genome data set. This server will be running in an Azure VM (hopefully a container) and will access the data via cloud data access methods.

**Due Date : 2016, April 25**

Next milestone will transition over to using protocol buffers. More on that as we get closer.