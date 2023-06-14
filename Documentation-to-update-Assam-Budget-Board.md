Welcome to the assam-state-budget-board wiki!

### Documentation to update Assam Budget Board:
#### Frameworks:
1) Django CMS for both backend and frontend 
2) Mysql to store data
3) Dataviz lab for frontage bar visualisation

#### Data:
Budget Expenditure and Receipts data is received from Assam Finance Department as excel files

#### Pages:
1) Home page:
    * Budget Profile Section:
        1) Content: Editable from frontend with cms plugin  _Budget Text_
            > Fiscal year must be updated and values of total expenditure, total receipts and percentage + or - is given by. Arun
        2) Visualisation: 
             There are two links required to update the visualisation:
             1) Budget Profile Data: Updated dataset given by Arun and hosted on server in *assam_budget_board/static_folder* [Example](https://assam2023.openbudgetsindia.org/static/bd_new1.csv)
             2) Budget Profile Links: Usually same as previous fiscal year. No updates required. This file is hosted on server in *assam_budget_board/static_folder*. [Example](https://assam2023.openbudgetsindia.org/static/bl.csv)
             3) Plugin name: _Budget Profile_ (editable from frontend)
    * Budget Highlights Home Page Section:
        1) Content: Editable from frontend with cms plugin _Section 2 - Text
            > Only Fiscal Year change is required
        2) Visualisation:
            * Taken from dataviz lab, data manually prepared by Arun [Example](https://github.com/cbgaindia/dataviz-lab/blob/union-budget-board-2021/visualisations/assam-budget-board/Expenditure_receipts_2022/rec_exp.csv):
            * Copy previous year Expenditure_Receipts_{fiscal Year} and rename using present Fiscal year folder path: Expenditure_Receipts_{Fiscal Year} in path _visualisations/assam-budget-board/_
            * Update .csv file with recent data and change fiscal year in .html file
            * Update the visualisation path in plugin _Section 2 - Graph_
            ```
            Server:
            cbga@ec2-54-220-172-107.eu-west-1.compute.amazonaws.com
            ```
    * Update fiscal year in last section using _Card 1 - Text Content_ and _Card 2 - Text Content_ plugins

2) Budget Highlights:
    * Content:
        > Given by Arun, edit using frontend with Budget Highlights Points
    * Visualisation:
        1. Data is prepared by Arun 
        2. Updated on Open Budgets India. [Example](https://openbudgetsindia.org/dataset/assam-budget-2023-24-year-wise-summary-of-budget-provisions)
        3. Link of csv file is then uploaded on plugin _Budget Highlights_

3) Expenditure (Summary):
     1. Bubble Chart Viz, data prepared by Arun.
         *  Uploaded on Open Budgets India. [Example](https://openbudgetsindia.org/dataset/assam-budget-2023-24-grant-wise-summary-of-budget-provisions-manage)
         * Link of csv file is updated using _Grant Summary_ plugin.
         > Content will automatically get updated  
     2. Table:
         * Same data is on Open Budgets India uploaded, few changes in column name are required.

4) Expenditure (All Grants):
     1. Data is prepared by main budget expenditure file given by Assam Finance Department and uploaded on Open Budget India
     2. The consolidated data is broken into individual grant files after applying several transformations. All these files are then uploaded to CKAN. This is done using data pipeline API request. [Github code link](https://github.com/CivicDataLab/opub-generic-pipeline/tree/assam_dashboard_pipeline)
```     
{
 "pipeline_name": "pipe14",
 "data_url": "https://docs.google.com/spreadsheets/d/1z52IRRcn3Q6AFdVATi0WaLpF8MoxopqU/export?format=csv",
  "transformers_list" : [{"name": "split_column",
   "order_no": 1, 
   "context": {"column": "Head of Account",
   "sep": "-",
   "new_cols": ["Major Head Code","Sub Major Head Code","Minor Head Code","Sub Head Code","Sub Sub Head Code","Detail Head Code","Sub Detail Head Code"]
   } },
   {
       "name": "rename_column",
       "order_no":2,
       "context":{"rename_dict":
       {
           "Actuals 2021_22":"Actuals 2021-22",			
           "Budget 2022_23":"Budget 2022-23",	
           "Revised 2022_23":"Revised 2022-23",	
           "Budget 2023_24":"Budget 2023-24",
           "Grant Name": "Grant Number"
       }
       }
   },
   {"name" : "merge_columns", 
      "order_no" : 3, 
      "context": {"columns":["Head of Account","Plan Status", "GA", "Voted / Charged"], 
      "output_column":"Head of Account",
      "drop_flag":"False", 
     "separator":"-"}},
     {"name" : "merge_columns", 
      "order_no" : 4, 
      "context": {"columns":["Major Head Description","Sub Major Head Description","Minor Head Description","Sub Head Description","Sub Sub Head Description","Detail Head Description","Sub Detail Head description"], 
      "output_column":"Head Description in English",
      "drop_flag":"False", 
     "separator":"$"}},
     {"name": "split_into_files_and_upload_to_ckan",
   "order_no": 5, 
   "context": {}}
    ]
}
````
    3. List of Grant names and their urls is created in two different files and hosted on server to run the script for creating multiple grant pages. Following are file names and examples:
       * (page_titles)[https://github.com/CivicDataLab/assam-state-budget-board/blob/develop-1.0/assam_budget_board/static/page_titles]
       * (urls.txt)[https://github.com/CivicDataLab/assam-state-budget-board/blob/develop-1.0/assam_budget_board/static/urls.txt]
       * Script used: https://github.com/CivicDataLab/scripts-repo/commit/db379824a82c221c774212b158c4006b065d90a7
       * Path to upload these two files on server: _assam_budget_board/static_
    4. Using ```python manage.py shell``` following script is run:
       ```
       from cms import api
       from cms.models import Page
       from cms.models.placeholdermodel import Placeholder
       from cms.models.pluginmodel import CMSPlugin
       from cms.plugin_base import CMSPluginBase
       from cms.plugin_pool import plugin_pool

       title = open('assam_budget_board/static/page_titles', "r")
       urls = open('assam_budget_board/static/urls.txt', "r")
       url = []
       titles = []
       for x in urls:
           url.append(x.strip('\n'))

       for y in title:
           titles.append(y.strip('\n'))
  
       def run():
           for i in range(0,81):
               page = api.create_page(title= titles[i],language='en',template='content_1.html',parent= Page.objects.get(pk=11))
               placeholder = page.placeholders.get(slot='grant placeholder')
               api.add_plugin(placeholder,'ExpenditureGrantPlugin', language = 'en', position = 'first-sibling', **{'url': url[i]})
       run()
       ```
Note: The steps 3 and 4 mentioned above are not part of the pipeline currently as the code needs to be run on the CMS server itself by getting into django-shell. These two steps are manual as of now. 
       > Need to add code for publishing each page using script only (enhancement feature)
* Receipts:
    1) Visualisation: Data is updated on Open Budgets India. [Example](https://openbudgetsindia.org/dataset/assam-budget-2023-24-revenue-receipts)
    2) Link of recent data is updated on the platform in CMS PLUGIN *Receipts*
          
       