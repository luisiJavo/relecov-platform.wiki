> ## Submit
```
<form method="post" enctype="multipart/form-data" name="sampledata"  id="sampledata" class="form-horizontal well" style="min-height: 500px;">
                                                    {% csrf_token %}
                                                    <div class="scrolling-wrapper">
                                                        <input type="hidden" name="action" value="sampledefinition"/>
                                                        <div id="spreadsheet"></div>
                                                        <br>
                                                    </div> <!--  end of scrolling  -->
                                                        <script>
                                                            var data = [[]];//initialized with 6 empty rows

                                                            var table1 = jspreadsheet(document.getElementById('spreadsheet'), {
                                                                data:data,
                                                                //csvHeaders:true,
                                                                //tableOverflow:false,
                                                                columns: [
                                                                    {% for item in m_form.samples %}
                                                                        {% if "date" in item.Format %}
                                                                            { type: 'calendar', title: "{{item.Label}}", width:280 },
                                                                        {% else %}
                                                                            { type: 'text', title: "{{item.Label}}", width:280 },
                                                                        {% endif %}
                                                                    {% endfor %}
                                                                ],
                                                                allowInsertColumn:false,
                                                                allowDeleteColumn:false,
                                                                allowRenameColumn:false,
                                                                csvFileName:'Metadata_download',
                                                                minDimensions:[{{m_form.samples|length}},6],
                                                            });
                                                        </script>
                                                    <br><br>
                                                    <br>
                                                    <input type="button" value="Download Spreadsheet" onclick="table1.download()"/>
                                                    <input class="btn pull-right btn-primary" type="submit" value="Submit">
                                                </form>
            
                                                <script>
                                                        $( document ).ready(function () {
                                                            $("#sampledata").submit(function(e){
                                                            //stop submitting the form to see the disabled button effect
                                                            // e.preventDefault();
                                                            //disable the submit button
                                                                var table_data = table1.getData();
                                                                var data_json = JSON.stringify(table_data);
                                                                $("<input />").attr("type", "hidden")
                                                                    .attr("name", "table_data")
                                                                    .attr("value", data_json)
                                                                    .appendTo("#sampledata");
                                                                $("#btnSubmit").attr("disabled", true);
                                                                return true;
                                                                });
                                                        });
                                                </script>

```


> ## JExcel

> ## Tab