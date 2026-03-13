_**NO LONGER VALID! TO BE UPDATED TO ALIGN WITH LATEST RELEASE OF ACAL (v1.0).**_

To support the discussion [#38](https://github.com/oasis-tcs/xacml-spec/discussions/38), here is a UML class diagram proposed as agnostic model for the Policy syntax, based on current XACML 4.0 draft schema and latest issues (Request/Response data models still need to be added to get a complete XACML model):

![UML class diagram](https://github.com/user-attachments/assets/a748a46c-7892-4cad-8ba6-010923d67588)

This class diagram relies on the new UML profile below for the definitions of the custom stereotypes (`RestrictedString`, `Meta`, etc.): 

![UML profile](https://github.com/user-attachments/assets/b516cf53-cbca-48a2-923d-e162e76c5303)

The choice of UML is mainly to have a graphical notation and a corresponding machine-readable data model that can be translated to XML schema and JSON schema as priority targets, but also schemas/grammars for other formats in the future as the need arises (YAML, CBOR...). Note that the JSON schema may be used for YAML as well to some extent.

To explore the UML diagrams in more details, you may import the projects in the [ZIP file](https://github.com/user-attachments/files/18807591/XACML4_draft_UML_Papyrus_projects.zip) into [Eclipse Papyrus](https://eclipse.dev/papyrus/) (tested with v6.7.0 - 2024-06).