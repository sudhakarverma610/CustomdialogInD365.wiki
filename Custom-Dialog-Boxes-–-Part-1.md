
### **Custom Dialog Boxes – Part 1 (Overview)**

**Background:**
In July 2017, Microsoft deprecated the traditional dialog processes in Dynamics 365, introducing task flows as their replacement. While task flows offer certain advantages, they come with limitations:

- **Single Entity Interaction:** Task flows are confined to a single entity, restricting cross-entity operations.
- **Rigid Layouts:** They enforce a linear layout, limiting customization and potentially impacting user experience.

**Introducing Custom Dialog Boxes:**
Bob Guidinger explores the potential of "Dialog Boxes" within the solution explorer. These are essentially system forms equipped with custom controls, leveraging the Custom Control Framework (CCF) to provide a tailored user experience. Examples include the Import Wizard and Switch Process dialogs.

**Creating a Custom Dialog Box:**
Bob outlines a method to create custom dialog boxes:

1. **Export a Blank Solution:**
   - Begin by creating and exporting a blank solution. This provides the `solution.xml` and `customizations.xml` files.

2. **Modify `customizations.xml`:**
   - Introduce a `<Dialogs>` element to define system forms not tied to any entity:
     ```xml
     <ImportExportXml>
       <Dialogs>
         <Dialog>
           <IsCustomizable>1</IsCustomizable>
           <IsTabletEnabled>1</IsTabletEnabled>
           <CanBeDeleted>1</CanBeDeleted>
           <IntroducedVersion>1.0.0.0</IntroducedVersion>
           <UniqueName>CustomDialog</UniqueName>
           <LocalizedNames>
             <LocalizedName description="Custom Dialog" languagecode="1033" />
           </LocalizedNames>
           <Descriptions>
             <Description description="Shows the custom dialog process." languagecode="1033" />
           </Descriptions>
           <FormId>{22222222-2222-2222-2222-222222222222}</FormId>
           <FormXml>
             ...
           </FormXml>
         </Dialog>
       </Dialogs>
     </ImportExportXml>
     ```

3. **Define the Form XML:**
   - Within the `<FormXml>` tag, specify the layout, including headers, tabs, and controls. For example:
     ```xml
     <forms>
       <form>
         <header id="{20A88883-CFD3-49AC-A0AC-7A5A5916B494}">
           <rows>
             <row>
               <cell id="{B65D2006-F3EF-4A95-BAAC-AAA10F4CB370}">
                 <labels>
                   <label description="Custom Dialog" languagecode="1033" />
                 </labels>
                 <control id="FormHeader" classid="{39354e4a-5015-4d74-8031-ea9eb73a1322}" isunbound="true">
                   <parameters>
                     <IsTitle>true</IsTitle>
                   </parameters>
                 </control>
               </cell>
             </row>
           </rows>
         </header>
         <tabs>
           <tab id="{4096ED0D-B54B-4A90-8E14-6DE2F97EE1DF}" verticallayout="true" name="Tab">
             <labels>
               <label description="This is a tab." languagecode="1033" />
             </labels>
             <tabfooter id="{303f1bb7-3f05-423b-8b27-135b552b8375}">
               <rows>
                 <row>
                   <cell id="{7B9024DA-67E3-48F6-A29D-90675D51A66D}">
                     <labels>
                       <label description="Close" languagecode="1033" />
                     </labels>
                     <control id="tab1footerclose" classid="{00ad73..." />
                   </cell>
                 </row>
               </rows>
             </tabfooter>
           </tab>
         </tabs>
       </form>
     </forms>
     ```

**Considerations:**
- **Unsupported Customization:** This approach is considered unsupported by Microsoft. Use it with caution, especially in production environments.
- **Complexity:** Modifying the `customizations.xml` requires a good understanding of the Dynamics 365 form schema.

---

**Further Reading:**
For more insights and advanced techniques on custom dialogs in Dynamics 365, consider exploring the following resources:

- **Dynamics 365 - Custom Dialogs in UCI - Part 2:** This blog post delves deeper into creating custom dialogs, building upon the foundation laid by Bob Guidinger. 

- **Customizations.xml Advanced Hacks:** This article discusses advanced customization techniques, including working with the `customizations.xml` file. 

---

