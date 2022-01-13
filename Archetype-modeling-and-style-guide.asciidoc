= Scores & Scales
:toc: macro
:toc-title: Content
ifdef::env-github[]
:tip-caption: :bulb:
:note-caption: :information_source:
:important-caption: :heavy_exclamation_mark:
:caution-caption: :fire:
:warning-caption: :warning:
endif::[]

toc::[]

Sources used in this guide: https://openehr.atlassian.net/wiki/spaces/healthmod/pages/304742407/Archetype+content+style+guide

== Archetype concept name and ID

All score/scale concepts should be modeled using an OBSERVATION ENTRY and English as the default language.

[cols="15%h,35%d,50%a",stripes=none]
|===
||Description|Example

|Archetype ID
|Use only the acronym (where possible) without the word 'scale' or 'score' - unless it is necessary to distinguish from another archetypes with a similar name.

Use lowercase.

If special charachters are used in the acronym replace them with underscores.
|
[quote.excerpt]
Apgar score - OBSERVATION.apgar +
Braden scale - OBSERVATION.braden

[quote.excerpt]
(ESAS-r) - OBSERVATION.esas_r

|Concept name
|Model as the full name of the score or scale.

If the name is also used as an acronym, model the name in capitals, including the acronym in parenthesis.

If the most common known name is an acronym, use the acronym as the name.
|
[quote.excerpt]
Edmonton Symptom Assessment System Revised (ESAS-r) +
HAS-BLED score +
ACVPU score

|===

== Metadata

All text should have a full stop or equivalent at the end of the description. No additional spaces or empty lines should be present after the full stop. If a list is required within the text, use hyphens ('-') followed by a space and then the subsequent text, not commencing with capitals.

[TIP]
====
The archetype is intended to capture blood pressure measurements in all clinical scenarios - for example: +
- self-measurement with a home blood pressure machine; +
- an emergency assessment of systolic using palpation and a sphygmomanometer; +
- measurements taken in clinical consultations or during exercise stress testing; and +
- a series of measurements made by a machine in Intensive Care.
====

[cols="15%h,35%d,50%a"]
|===
||Description|Example

|Concept description
|Record an explanation of the concept being recorded.
|
[quote.excerpt]
An assessment score used to predict the risk of stroke in patients with atrial fibrillation.

|Concept comment
|Add a reference to the year the original score/scale was published in the original/primary literature.
|
[quote.excerpt]
Original version, c 1970

image::https://github.com/gdl-lang/common-clinical-models/blob/master/img/archetype_concept_comment.png[]

|Purpose
|Record the reason for using this archetype to record data, not to describe the purpose of the score or scale itself.
|
[quote.excerpt]
To record the results for each component parameter and their total sum for the ATRIA stroke risk score.

|Use
|Record how the archetype might be used in an implementation, not how to perform the assessment. Any description regarding how to perform the assessment should should be done in the Use section of a GDL2 guideline.

Start the first sentence with the standard phrase "Use to record...".

Additional information might provide guidance to modellers or implementers about how to utilise the archetype in templates or clinical systems.
|
[quote.excerpt]
Use to record the results for each component parameter and their total sum for the ATRIA stroke risk score.

|Misuse
|Refer to other similar concepts in the common-clinical-models repo that this archetype should not be used for. Start the text with "Not to be used"... .
|
[quote.excerpt]
openEHR-EHR-OBSERVATION.msofa.v0 +
Not to be used for recording information related to Qsofa. Use instead openEHR-EHR-OBSERVATION.qsofa.v0

|Authorship lifecycle
|Set to "Author draft"
|
[NOTE]
====
The openEHR international community is using +
"in_development" as the initial lifecycle state. +
However that option is missing from the modeling tools.
====

|Copyright
|Use © Cambio CDS
|

|License
|Leave empty
|

|Keywords
|Use academic format.

All keywords should be lowercase

Acronyms shoud be used as a single keyword. Each word used in the full name should be listed as individual keywords.

Keywords including person names should start with a capital letter.
|
[quote.excerpt]
CHA2D2-VASc +
congestive heart failure +
hypertension +
age +
diabetes +
stroke +
vascular disease +
sex

[quote.excerpt]
Alzheimer's disease

|Authorship
|Use personal information for Name, Email, Contact.

Organization: use "Cambio CDS".

Date: Enter the date the archetype was created with the format YYYY-MM-DD
|

|Translation
|If an archetypes is required to be translated use personal information for Name and Email.

Organization: use "Cambio CDS".
|image::https://github.com/gdl-lang/common-clinical-models/blob/master/img/archetype_translator_information.png[]

|References
|References within published archetypes should be consistent with Citing Medicine, 2nd edition - 
The NLM Style Guide for Authors, Editors, and Publishers

Do not use a numbered list.

Seperate each reference with a new line.
|If a reference is not available in the https://www.ncbi.nlm.nih.gov/[National Library of Medicine] use the guide provided in https://www.ncbi.nlm.nih.gov/books/NBK7256/?amp=&depth=2.

If a reference is available in the https://www.ncbi.nlm.nih.gov/[National Library of Medicine] use the Cite button and on the new dialog select the NLM format.

image::https://github.com/gdl-lang/common-clinical-models/blob/master/img/nlm_cite.png[]

|===

== Data elements

All elements should be listed in the same sequence as the original source. The total score/ratio should always be listed last.

[cols="15%h,35%a,50%a"]
|===
|Name
|The name should be identical to that of the original source. Any information in a parenthesis should be carried to the element description.

The name of a total score or calculated ratio should not contain the name of the score or scale.

For scales or classifications that do not involve calculating a total score, the scale result element should be given the name of the scale or classification.
|
[quote.excerpt]
Original source: Patient touches bed or table with hemiplegic elbow (shortens hemiplegic side and lengthens unaffected side) and returns to starting position +
Element name: Patient touches bed or table with hemiplegic elbow and returns to starting position

[quote.excerpt]
"Total score" instead of "CHA2DS2-VASc score"

[quote.excerpt]
"ACVPU" instead of "ACVPU score"

|Description
|Add any supplementary information from the original source (usually in the form of footnotes) related to a variable.

If no description is available for an element remove the '*' and leave it empty.

Add the following text in the description of a Total score: "The total sum of each component parameter for the 'NAME OF SCORE/SCALE' "
|
[IMPORTANT]
====
The removal of * is only done by reviewers +
due to a bug in the archetype editor.
====

[quote.excerpt]
"The total sum of each component parameter for the Aldrete score."

|Numeric variables
|Elements that are modeled after numeric variables should have:

* Max and Min attributes set when applicable
* Decimal places should be set by default to 3 unless specified by the original source, or for the needs of better accuracy in consequent calculations.
* All available units included in the original source

If the element is a total score/ratio and a DV_QUANTITY is used select the property "Qualified real" and unit "1".
|

|Variables with multiple selections
|Use DV_ORDINAL for elements that are modeled after selection variables that are used in the calculation of a total score.

Use DV_CODED_TEXT for elements that are modeled after selection variables that are **not** used in the calculation of a total score.
|
[NOTE]
====
DV_ORDINAL can be used to model selection variables +
with negative values

openEHR has implemented a new type DV_SCALE +
which allows the modeling of selection +
variables with decimal values. +
However this type of element is not available currently +
in any of the archetype editing tools or +
supported by the GDL2 editor. +
Therefore DV_ORDINAL should also be used +
(requires editing the archetype outside of archetype editor)
====

[CAUTION]
====
It will not be possible to open an archetype +
in the archetype editor after adding +
a decimal value to an ordinal.
====

[NOTE]
====
In some rare cases DV_ORDINAL might be preferable +
compared to a DV_CODED_TEXT +
element, even if it's not used in a total score +
calculation in order to reduce the complexity +
of the rules in a GDL2 guideline.
====

|Value name
|The name should be identical to that of the original source. Any information in a parenthesis should be carried to the value description.

Elements that use the same names for their values should re-use the existing names (terms) instead of recreating them (same at code).
|To re-use existing terms for a DV_CODED_TEXT click on the '...' icon and from the new dialog window select the desired names.

image::https://github.com/gdl-lang/common-clinical-models/blob/master/img/reuse_terms.png[]

It is not possible to re-use existing terms for a DV_ORDINAL within the Archetype Editor. Instead the archetype must be edited outside of archetype editor.

|Value description
|Add any supplementary information from the original source (usually in the form of footnotes) related to a value.

If no description is available for a value remove the '*' and leave it empty.
|
[IMPORTANT]
====
The removal of * is only done by reviewers +
due to a bug in the archetype editor.
====

|Groups
|Do not use any grouping for the variables or result(s). The data should be modeled flat. Exceptions to this are scales that require grouping.
|
Assessment:

* Activity
* Respiration
* Circulation

Results:

* Total score

The above grouping should be avoided

Example of a scale that requires grouping: https://www.mdcalc.com/trunk-impairment-scale#evidence

|Clinical interpretation
|Only to be added to a score/scale archetype if it is usually part of the formal score/scale representation.

Although the archetype https://ckm.openehr.org/ckm/archetypes/1013.1.176[openEHR-EHR-EVALUATION.health_risk.v1] should be used for the interpretation of a score/scale, that is not possible due to DV_ANY and DV_CHOICE not being supported by the GDL2 editor. Therefore, the interpretation should be modeled in a new EVALUATION archetype. The id of the archetype should contain the same id of the score/scale archetype with the "_assessment" added to it.
|
[quote.excerpt]
openEHR-EHR-OBSERVATION.msofa.v0 +
openEHR-EHR-EVALUATION.msofa_assessment.v0

|===

== Events

If only to be used at a single point in time, set the default event to 'Any point in time event' (0..*) unless it is clinically reasonable to record interval events with multiple records committed over a time period, averages or maximums etc. This is unusual with scores or scales (as opposed to being a common requirement with clinical measurements such as weight or pulse rate).

Add the following text in the description: "Default, unspecified point in time or interval event which may be explicitly defined in a template or at run-time."

image::https://github.com/gdl-lang/common-clinical-models/blob/master/img/archetype_events.png[width=700]

== Protocol

Enable Protocol in the archetype and add a CLUSTER type slot. Name the cluster "Extension".

Add the following text in the description: "Additional information required to extend the model with local content or to align with other reference models or formalisms."

Add the following text in the comment "For example: local information requirements; or additional metadata to align with FHIR.".

Select "Include all".

image::https://github.com/gdl-lang/common-clinical-models/blob/master/img/archetype_protocol.png[width=700]

image::https://github.com/gdl-lang/common-clinical-models/blob/master/img/archetype_protocol_comment.png[width=700]