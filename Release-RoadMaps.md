# Table of Contents

- [Release 2 Roadmap](#release-2-roadmap)
  - [Iteration 5: Due Nov 24th](#iteration-5-due-nov-24th)
  - [Iteration 6: Due before December 29th](#iteration-6-due-before-december-29th)
  - [Iteration 7: Due Jan 27th](#iteration-7-due-jan-27th)
  - [Release 2 (Iteration 8): Due Jan 26th](#release-2-iteration-8-due-jan-26th)

- [Release 3 Roadmap](#release-3-roadmap)
  - [Iteration 9: Due Feb 9th](#iteration-9-due-feb-9th)
  - [Iteration 10: Due Feb 23rd](#iteration-10-due-feb-23rd)
  - [Iteration 11: Due Mar 8th](#iteration-11-due-mar-8th)
  - [Iteration 12: Due Mar 26th](#iteration-12-due-mar-26th)
  - [Release 3 (Iteration 13): Due Apr 9th](#iteration-13-due-apr-9th)
# Release 2 Roadmap

This page outlines the planned tasks and goals for Release 2, including all iterations leading up to the release. Each iteration specifies tasks, assigned team members, dependencies, and completion dates.

---

## Iteration 5: Due Nov 24th

- **[Configure Multi-Environment Deployment Setup](https://github.com/XavierGuertin/WildfireVisualizationProject/issues/98)** – Assigned to: Xavier
- **[MISSING TESTS (of previous iteration)](https://github.com/XavierGuertin/WildfireVisualizationProject/issues/99)**
- **[REFACTORING FRONTEND (of previous iteration)]**
  - [Add Endpoint Modification Prompt in Settings](https://github.com/XavierGuertin/WildfireVisualizationProject/issues/100)
  - [Add Load Dataset Button with Loading Screen](https://github.com/XavierGuertin/WildfireVisualizationProject/issues/101)
  - [Refactor Loading Bar to Show Progressive Loading](https://github.com/XavierGuertin/WildfireVisualizationProject/issues/102)
  - [Standardize and Refactor Frontend for Consistent Design and Maintainability](https://github.com/XavierGuertin/WildfireVisualizationProject/issues/103)
- **[E2E TESTS](https://github.com/XavierGuertin/WildfireVisualizationProject/issues/104)** – Backlog; Liam expressed interest in handling this
- **[Create connection with Geoserver](https://github.com/XavierGuertin/WildfireVisualizationProject/issues/80)** – Assigned to: Ali & Phil  
  - _Note: Remove MapTiler integration in favor of GeoServer._
- **[Design the database schema for wildfire and geospatial data](https://github.com/XavierGuertin/WildfireVisualizationProject/issues/41)** – Assigned to: Sam & Phil
- **[Create Endpoints for Backend]**
  - [Create Endpoints to Reset Data](https://github.com/XavierGuertin/WildfireVisualizationProject/issues/84)
  - [Create Endpoints to Pull Map Data](https://github.com/XavierGuertin/WildfireVisualizationProject/issues/83)
  - _Predecessor:_ [Define and document API endpoints for data interaction between frontend and backend](https://github.com/XavierGuertin/WildfireVisualizationProject/issues/42)

---

## Iteration 6: Due before December 29th

- **[Initialize Database and Dockerize PostgreSQL Instance](https://github.com/XavierGuertin/WildfireVisualizationProject/issues/79)** – Assigned to: Louis  
  - _Predecessor:_ [Design the database schema for wildfire and geospatial data](https://github.com/XavierGuertin/WildfireVisualizationProject/issues/41)
- **[Create DataPuller and connect to endpoint](https://github.com/XavierGuertin/WildfireVisualizationProject/issues/82)**  
  - _Predecessor:_ [Design the database schema for wildfire and geospatial data](https://github.com/XavierGuertin/WildfireVisualizationProject/issues/41)
- **[Create DataConverter for STAC Data](https://github.com/XavierGuertin/WildfireVisualizationProject/issues/81)** – Assigned to: Justin (DTO)  
  - _Predecessor:_ [Design the database schema for wildfire and geospatial data](https://github.com/XavierGuertin/WildfireVisualizationProject/issues/41)

---

## Iteration 7: Due Jan 27th

- **[BACKEND COMPONENT TASKS]**
- **[Add toggle control for filtering datasets by region](https://github.com/XavierGuertin/WildfireVisualizationProject/issues/52)**

---

## Release 2 (Iteration 8): Due Jan 26th

- **[REST]**

---
------------
# Release 3 Roadmap

---

## Iteration 9: Due Feb 9th

- **[Factory Reset Does Not Clear Dataset Panel or Polygon](https://github.com/XavierGuertin/WildfireVisualizationProject/issues/178)** – Assigned to: Xavier
- **[Reset Button Should Only Reset Application Parameters](https://github.com/XavierGuertin/WildfireVisualizationProject/issues/177)** – Assigned to: Xavier
- **[Factory Reset Button](https://github.com/XavierGuertin/WildfireVisualizationProject/issues/174)** – Assigned to: Xavier
- **[Saving Application Settings v2](https://github.com/XavierGuertin/WildfireVisualizationProject/issues/173)** – Assigned to: Xavier
- **[Settings Button Displays Config File (Non-Editable)](https://github.com/XavierGuertin/WildfireVisualizationProject/issues/171)** – Assigned to: Xavier
- **[Initial Open of the Application Requires a Valid Endpoint (If Config is Empty)](https://github.com/XavierGuertin/WildfireVisualizationProject/issues/169)** – Assigned to: Xavier
- **[Update Configuration Management](https://github.com/XavierGuertin/WildfireVisualizationProject/issues/166)** – Assigned to: Xavier
- **[Create DataConverter for STAC Data](https://github.com/XavierGuertin/WildfireVisualizationProject/issues/81)** – Assigned to: Adissuu
- **[Add Endpoints for Filtered datasets](https://github.com/XavierGuertin/WildfireVisualizationProject/pull/158)** – Assigned to: Yasmine
- **[Dataset Selection Panel](https://github.com/XavierGuertin/WildfireVisualizationProject/issues/132)** – Assigned to: Yasmine

---

## Iteration 10: Due Feb 23rd

- **[Metadata container stays open after factory reset with previous dataset information](https://github.com/XavierGuertin/WildfireVisualizationProject/issues/189)** – Assigned to: Xavier
- **[Notification Prompts Should be on the Highest Z-Index](https://github.com/XavierGuertin/WildfireVisualizationProject/issues/180)** – Assigned to: Xavier

---

## Iteration 11: Due Mar 8th

- **[CleanUp - Remove Mock and unused methods](https://github.com/XavierGuertin/WildfireVisualizationProject/issues/208)** – Assigned to: Xavier
- **[Display STAC Items onto Frontend Map](https://github.com/XavierGuertin/WildfireVisualizationProject/issues/207)** – Assigned to: Liam
- **[Avoid Logging Entire SQL Queries](https://github.com/XavierGuertin/WildfireVisualizationProject/issues/199)** – Assigned to: Xavier
- **[Avoid Hard-Coding URLs, Use Properties File Instead](https://github.com/XavierGuertin/WildfireVisualizationProject/issues/198)** – Assigned to: Xavier
- **[Unclear Purpose of File and Directory](https://github.com/XavierGuertin/WildfireVisualizationProject/issues/196)** – Assigned to: Xavier
- **[Remove Mock Implementation that was created in early stage](https://github.com/XavierGuertin/WildfireVisualizationProject/issues/195)** – Assigned to: Xavier
- **[Previously selected dataset button stays active on loading of endpoint collections](https://github.com/XavierGuertin/WildfireVisualizationProject/issues/192)** – Assigned to: Sam
- **[Display Loading Progress Bar](https://github.com/XavierGuertin/WildfireVisualizationProject/issues/134)** – Assigned to: Sam
- **[MapContext Refactoring](https://github.com/XavierGuertin/WildfireVisualizationProject/issues/212)** – Assigned to: Phil
- **[Wildfire Synthetic Controls + Timelapse Animations](https://github.com/XavierGuertin/WildfireVisualizationProject/issues/188)** – Assigned to: Lo-vil

---

## Iteration 12: Due Mar 26th

- **[Display Dataset Timestamps](https://github.com/XavierGuertin/WildfireVisualizationProject/issues/270)** – Assigned to: Yasmine
- **[Toggle dataset button does not revert back when toggled again](https://github.com/XavierGuertin/WildfireVisualizationProject/issues/245)** – Assigned to: Sam
- **[Enhance Filtering of Datasets](https://github.com/XavierGuertin/WildfireVisualizationProject/issues/237)** – Assigned to: Lo-vil
- **[Run the application with a single command instead of multiple Docker commands](https://github.com/XavierGuertin/WildfireVisualizationProject/issues/223)** – Assigned to: Sam
- **[Display Dataset Info](https://github.com/XavierGuertin/WildfireVisualizationProject/issues/176)** – Assigned to: Sam
- **[Unnecessary GeoServer Config Files Are Being Stored in Version Control](https://github.com/XavierGuertin/WildfireVisualizationProject/issues/255)** – Assigned to: Sam
- **[Improve exception handling utility](https://github.com/XavierGuertin/WildfireVisualizationProject/issues/214)** – Assigned to: Yasmine
- **[Add Missing French Translations for AvailableDatasets component](https://github.com/XavierGuertin/WildfireVisualizationProject/pull/274)** – Assigned to: Yasmine
- **[Filter feature labels not translated to French](https://github.com/XavierGuertin/WildfireVisualizationProject/issues/266)** – Assigned to: Yasmine
- **[Ensure All Toast Messages Use i18n and Remove Hardcoded Strings](https://github.com/XavierGuertin/WildfireVisualizationProject/issues/291)** – Assigned to: Fetyali7
- **[Chore(frontend) : Fix Maintainability Issues - SonarQube](https://github.com/XavierGuertin/WildfireVisualizationProject/issues/221)** – Assigned to: Xavier
- **[Integrate the Synthetic Wildfire Assets](https://github.com/XavierGuertin/WildfireVisualizationProject/issues/251)** – Assigned to: Xavier, PFratt, im-samwong
- **[Loaded Label Not Resetting on Factory Reset](https://github.com/XavierGuertin/WildfireVisualizationProject/issues/287)** – Assigned to: Yasmine
- **[Reduce Frontend API calls](https://github.com/XavierGuertin/WildfireVisualizationProject/issues/213)** – Assigned to: eo2000
- **[Create More E2E Tests](https://github.com/XavierGuertin/WildfireVisualizationProject/issues/285)** – Assigned to: LiamDaigle
- **[Components Disappear on Map Full-Screen](https://github.com/XavierGuertin/WildfireVisualizationProject/issues/92)** – Assigned to: PFratt
- **[Frontend Documentation](https://github.com/XavierGuertin/WildfireVisualizationProject/issues/210)** – Assigned to: eo2000

---

## Release 3 (Iteration 13): Due Apr 9th

- **[Consider Using Spring Data Instead of JDBC Template](https://github.com/XavierGuertin/WildfireVisualizationProject/issues/197)** – Assigned to: Xavier
- **[Create yaml contracts to generate DTOs](https://github.com/XavierGuertin/WildfireVisualizationProject/issues/209)** – Assigned to: Adissuu

---

### Notes

- **[ ]** indicates tasks or issues that have not yet been created.
- Each iteration builds on previous tasks and dependencies, leading to the full completion of Release 3.
- Assignees are noted for each task to help with accountability and team coordination.
