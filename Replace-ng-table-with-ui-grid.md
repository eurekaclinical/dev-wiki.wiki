Document for replacing ng-table and use ui-grid.
If we need to display a large amount of data, for example, over 1000 rows, ng-table starts to have slow response. In this situation, use ui-grid will be the better choice.

### Add ui-grid project
<ul>
<li>Make sure a reference to ui-grid is available in index.html this will include both JS and CSS files</li>
<li>https://cdn.rawgit.com/angular-ui/bower-ui-grid/master/ui-grid.min.css</li>
<li>https://cdn.rawgit.com/angular-ui/bower-ui-grid/master/ui-grid.min.js</li>
</ul>

<ul>
<li>After making sure the library is available you will need to add ui-grid to the eureka app</li>
<li>Go to eureka\module.js</li>
<li>Add both: ui.grid and ui.grid.pagination</li>
<li>By adding both modules you will have access to grid and pagination inside Eureka</li>
</ul>

<ul>
<li>In the page where you are adding the grid add the below css snippet</li>
<p>
```
<style>
.myGrid {
    width: 800px;
    height: 250px;
  }
</style>"
```
</p>
<li> I will eventually move this style to a global style sheet</li>
</ul>

<ul>
<li>In the controller that is associated with the grid create 2 variables</li>
<li>The first variable will be used to define the table columns and attributes.  For example:</li>
<p>
```
    vm.columnDefs = [{
            name: ' ', field: 'edit',
            cellTemplate: '<a href="${editUrl}" title="Edit">' +
            '<span class="glyphicon glyphicon-pencil edit-icon" title="Edit"></span></a> ' +
            '<span class="glyphicon glyphicon-remove delete-icon" title="Delete"></span>'
        },
        { name: 'Name', field: 'name' },
        { name: 'Descripton', field: 'description' },
        { name: 'Type', field: 'type' },
        { name: 'Created', field: 'created_at', enableCellEdit: false, cellFilter: 'date:"longDate"' }]
```
</p>
<li> The above var columnDefs describes name of the column and field name which links to the data</li>
<li> The second variable will be the data.</li>
<p>
```
  vm.testData = [
            {
                'name': 'Vital1',
                'description': 'Description Data',
                'type': 'COHORT',
                'created_at': 1486327831997
            },
            {
                'name': 'Vital2',
                'description': 'Description Data',
                'type': 'COHORT',
                'created_at': 1486327831997
            }]
```
</p>
<li>The above variable testData is how the data should be structured, an array of objects</li>
</ul>

<ul>
<li>Now that you have 2 variables you can use the directive</li> 
<li>The directive will have 2 properties that will need values for the grid to display</li>
<li>grid-options which will take the grid definition</li>
<li>grid-data which will take the data to be displayed</li>
<p>
```
 <global-grid grid-options={{cohorts.columnDefs}} grid-data={{cohorts.testData}} class="grid"></global-grid>
```
</p>
<li>Above you can see how the variables defined are passed to the directive</li>
<li>You should be able to see the grid now</li>
</ul>

<ul>
<li>For a full example you can look at eureka\cohorts\views\test\</li>
<li>The test.html file we display an example of how to use the above grid and corresponding js file</li>
</ul>

<ul>
<li>More to come soon</li>
</ul>

