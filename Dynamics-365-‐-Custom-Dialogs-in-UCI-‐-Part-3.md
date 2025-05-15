You may wonder why is this part 3 when there is no part 1 and part 2. The reason is simple. Bob Guidinger already covered the introduction to the custom dialogs well enough and you can read about it [here](https://bguidinger.com/blog/custom-dialog-boxes-part-1) in his blog post. Please, do so, I’m going to refer to it quite often.

When I was reading the post, I immediately wanted to try it out in my own environment. However, the blog post doesn’t cover much about more complex ways of using custom dialogs. So I decided to deep dive into this topic.

I gave myself a task to create custom dialog replicating the one that shows up when user wants to close an opportunity as lost.

 

![](https://blog.networg.com/uploads/2019/06/Close-Opportunity-as-Lost.png)


You may wonder why is this part 3 when there is no part 1 and part 2. The reason is simple. Bob Guidinger already covered the introduction to the custom dialogs well enough and you can read about it [here](https://bguidinger.com/blog/custom-dialog-boxes-part-1) in his blog post. Please, do so, I’m going to refer to it quite often.

When I was reading the post, I immediately wanted to try it out in my own environment. However, the blog post doesn’t cover much about more complex ways of using custom dialogs. So I decided to deep dive into this topic.

I gave myself a task to create custom dialog replicating the one that shows up when user wants to close an opportunity as lost.



I started by making custom Customizations.xml file, where I defined the custom dialog, inside the “Dialogs” element. If you don’t know how to do it, you can follow the instructions in Bob’s blog post.

After that, I added the first field, which is the Status Reason field. It’s an OptionSet data type field, which is defined by a global option set. Note that you cannot use already existing fields, you have to always create new field and set the values equal to the existing field.

 ```xml
    </tabfooter>
    <columns>
        <column width="100%">
            <sections>
                <section id="{EB813F55-D4A8-4A95-AF10-162655D9FB91}" showbar="false" columns="1" name="Section">
                    <labels>
                        <label description="Information" languagecode="1033" />
                    </labels>
                    <rows>
                        <row>
                            <cell id="{28AB7101-C235-4DEF-A3A9-5B3915AE153B}">
                                <labels>
                                    <label description="Status Reason" languagecode="1033" />
                                </labels>
                                <control id="my_statuscode" classid="{3EF39988-22BB-4f0b-BBBE-64B5A3748AEE}" isunbound="true">
                                    <parameters>
                                        <OptionSetName>my_dialogoptionset</OptionSetName>
                                    </parameters>
                                </control>
                            </cell>
                        </row>
                    </rows>
                </section>
            </sections>
        </column>
    </columns>
    </tab>
    </tabs>
```
