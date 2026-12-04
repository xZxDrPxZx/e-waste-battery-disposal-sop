# E-Waste Battery Disposal SOP and Chain of Custody

Operational standard operating procedure and records templates for IT handling and disposal of spent UPS and lithium power-unit batteries, developed in the IT Help Desk role at **Viserion Grain Corp** (Visalia, CA; August 2026–present).

The process described here is in use, and the original battery backlog has been delivered to the recycling center. The formal SOP remains a draft, with a final version expected in January 2027.

## Summary

After joining the corporate IT team, I found that spent batteries from server-room UPS units and similar power equipment had accumulated with no IT procedure for handling or disposal. The backlog was almost 600 lb of batteries, at about 4.4 lb each, or roughly 136 batteries. Some lithium batteries were swollen or otherwise close to failure. Over about three months I researched the problem, asked to take ownership of the work, partnered with Safety on handling requirements, and designed a simple chain of custody: IT inventories the waste, stages it at a designated site on disposal day, and calls Maintenance; Maintenance takes custody (the handoff is logged with counts), stores the batteries, and sends them to a recycler; the recycler receipt comes back to me as the data custodian. The backlog has since been delivered to the recycling center under this process.

This repository contains a sanitized SOP template and log templates that reconstruct that process. They are not the company's official documents and contain no proprietary data.

## Author

**David Paramo**  
IT Help Desk Technician, Viserion Grain Corp  
M.S. in Cybersecurity (in progress), Southern New Hampshire University  

[paramo.david92@gmail.com](mailto:paramo.david92@gmail.com)

## The Problem

IT supports about 20 sites and is responsible for UPS units and other power equipment used in server rooms. When I arrived in August 2026, I found:

- An accumulation of almost 600 lb of batteries, mostly spent UPS and power-unit batteries. At about 4.4 lb each, that weight is roughly 136 batteries.
- Lithium batteries that were swollen or otherwise close to failure, creating a fire and safety hazard if they continued to be stored without a handling procedure.
- No SOP for how the IT team should handle, store, transfer, or dispose of these batteries, and no simple record of custody once the batteries left IT.

Without a defined process, the team could not reliably show what was on hand, who had it, or that it had been sent to a recycler.

## Role and Actions

I took this on as an IT Help Desk Technician and asked for ownership of the work. I am now the data custodian for e-waste inventory and disposal. My actions included:

- Researching the hazard, handling, and disposal problem over about three months
- Inventorying the waste stream and identifying damaged or swollen lithium batteries as a priority safety issue
- Working with Safety so they could provide handling requirements based on what IT actually had on hand
- Designing a disposal-day process that keeps the chain of custody short and clear: IT to Maintenance, Maintenance to the recycler, with the receipt returned to IT
- Defining the handoff record so that when Maintenance takes the batteries off IT's hands, the count and transfer are logged
- Authoring related e-waste and media-sanitization policies, which as of December 2026 were pending management approval

Safety remains the authority for handling requirements. Maintenance remains the authority for storage after the IT handoff and for transfer to the recycler. IT remains accountable for the inventory and for closing the record when the receipt comes back.

## Process

The operational flow is:

1. IT identifies spent or damaged UPS and power-unit batteries and logs them in the e-waste inventory.
2. Damaged or swollen lithium batteries are isolated and Safety is notified before they are stored with other waste.
3. On disposal day, IT stages the batteries at a designated site and calls Maintenance for pickup.
4. IT and Maintenance complete a custody handoff. The transfer is logged, including how many units left IT control.
5. Maintenance stores the batteries and later sends them to a recycler.
6. The recycler receipt is returned to the IT data custodian, who closes the inventory record.

```mermaid
flowchart TD
    A[IT identifies spent or damaged UPS or power-unit batteries] --> B[Log items in the e-waste inventory]
    B --> C{Damaged or swollen lithium battery?}
    C -->|Yes| D[Isolate the battery and notify Safety]
    C -->|No| E[Store pending disposal, following Safety guidance]
    D --> E
    E --> F[Disposal day: IT stages batteries at a designated site and calls Maintenance]
    F --> G[IT-to-Maintenance handoff: count, condition, and custody are logged]
    G --> H[Maintenance stores the batteries pending shipment]
    H --> I[Maintenance transfers the batteries to a recycler]
    I --> J[Recycler receipt is returned to the IT data custodian]
    J --> K[IT closes the inventory records]
```

## Results

- Identified an uncontrolled accumulation of almost 600 lb of UPS and power-unit batteries and the absence of an IT disposal SOP
- Flagged swollen or failing lithium batteries as a safety issue and involved Safety in the handling requirements
- Shipped the almost 600 lb backlog (roughly 136 batteries) to the recycling center through the new chain of custody
- Established a working chain-of-custody process with logged IT-to-Maintenance handoffs and recycler receipts returned to IT
- Assumed ongoing ownership as data custodian for e-waste inventory and disposal
- Placed the SOP process into use, with the formal document still in draft and expected to be finalized in January 2027
- Authored related e-waste and media-sanitization policies, pending management approval as of December 2026

This repository does not assign a dollar value or a shipment date to the work. Those details were not part of the source description.

## Frameworks and Guidance Referenced

The SOP template is informed by the following sources. It does not claim that the employer is certified to these frameworks, or that every battery chemistry is managed under the same rule.

- U.S. Environmental Protection Agency, Universal Waste Rule, 40 CFR Part 273, *Standards for Universal Waste Management*. The rule provides a streamlined hazardous-waste framework for batteries. EPA recommends that businesses consider managing used lithium batteries, including lithium-ion and lithium primary cells, as universal waste.
- California Department of Toxic Substances Control (DTSC) universal waste requirements, California Code of Regulations, Title 22, Division 4.5, Chapter 23 (including section 66273). The work took place in California, and handlers should follow applicable state labeling, containment, and accumulation requirements in addition to the federal rule. Some battery types, including certain automotive lead-acid batteries, may be managed under a different program.
- NIST Special Publication 800-88, *Guidelines for Media Sanitization*. This guidance applies when a device in the e-waste stream contains information storage media. It does not govern battery handling itself. Related media-sanitization policy work is noted in the SOP because UPS equipment and other devices can include storage media that should be sanitized before the device leaves IT control.
- U.S. Department of Transportation hazardous materials rules, referenced only at a high level for off-site shipment of lithium batteries, especially damaged cells. The template defers shipment decisions to Maintenance, Safety, and the recycler.

## Skills Demonstrated

Work in this project is relevant to governance, risk, and compliance (GRC), asset management, and IT operations roles:

- Identifying a control gap in asset disposition, safety, and recordkeeping
- Policy and SOP development, including a draft that is still moving through formal documentation
- Cross-functional coordination with Safety and Maintenance, with clear role boundaries
- Chain-of-custody design and evidence collection (inventory logs, handoff counts, recycler receipts)
- E-waste and asset inventory custodianship
- Hazard identification and risk mitigation for damaged lithium batteries
- Awareness of EPA and California universal-waste requirements, and of NIST SP 800-88 for media sanitization
- Keeping a process simple enough to use, while still producing an auditable record

## Repository Contents

| File | Description |
| --- | --- |
| [docs/IT_E-Waste_Battery_Disposal_SOP.md](docs/IT_E-Waste_Battery_Disposal_SOP.md) | Sanitized SOP template (markdown). Marked **Draft – final version expected January 2027**. |
| [docs/IT_E-Waste_Battery_Disposal_SOP_Draft.pdf](docs/IT_E-Waste_Battery_Disposal_SOP_Draft.pdf) | PDF of the same SOP template |
| [templates/e-waste-inventory-log.csv](templates/e-waste-inventory-log.csv) | Inventory log template, with clearly labeled example rows |
| [templates/chain-of-custody-log.csv](templates/chain-of-custody-log.csv) | Custody-transfer log template, with clearly labeled example rows |
| `README.md` | This overview |

## Sanitized Work Note

This repository is a portfolio reconstruction of an operational process. The SOP and logs are sanitized templates. They do not include internal company documents, coworker names, site addresses, vendor contracts, or official policy text. Employer names are used because they appear on my resume. Example rows in the CSV templates are fictional and marked as example data. The formal SOP at the employer is still a mock-up under revision; the process itself is already in use, and a final document is expected in January 2027.

## Contact

David Paramo — [paramo.david92@gmail.com](mailto:paramo.david92@gmail.com)
