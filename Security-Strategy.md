## Authentication & Authorization
**Requirement:** No user authentication or authorization is required <br/>
**Reason:** The application is accessible to all users <br/><br/>
![CRIMSystemRequirements_Login](https://github.com/user-attachments/assets/936a35c8-6cef-411d-846f-63d04af0bf38)

## Data Protection & Privacy
**Requirement:** No data protection or privacy measures are required <br/>
**Reason:** The stakeholder has not identified sensitive data or privacy concerns <br/><br/>
![CRIMSystemRequirements_Security](https://github.com/user-attachments/assets/78778c88-b263-469c-a310-4551dbd99a1b)

## Security Risks & Mitigation
Although the system does not handle authentication or sensitive data, the following risks have been identified and mitigated:
* **Stale/Corrupt Cached Data**:
  > * If cached data becomes outdated or corrupted, users might see incorrect wildfire data
  > * **Mitigation:** Implement cache expiration rules and validation timestamps
* **Local Data Exposure**:
  > * Cached data stored on a user's device could be accessed by other apps or attackers
  > * **Mitigation:** Store data in a secure location

## Code & Dependency Management
Regular security audits will be conducted on third-party dependencies (ex.GitHub Dependabot).



[System Requirements Document - Wildfire Visualization Platform.docx.pdf](https://github.com/user-attachments/files/19140718/System.Requirements.Document.-.Wildfire.Visualization.Platform.docx.pdf)
