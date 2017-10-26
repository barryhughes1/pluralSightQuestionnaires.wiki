Now we create 'Composite' Lightning Component to display a Questionnaire to be completed.

1. In Salesforce, create a Lighting Component called 'Questionnaire'. 

2. Add the following Javascript code to the controller

```javascript
({
	doInit : function(component, event, helper) {
		// This data gets injected into the example.html view
		// and is accessible using double brackets:
		// e.g. {{ recordTitle }}
		var json = {
		  "Title": "UAT Evaluation",
		  "questions": [
		        {
		          "name": "QUEST-0001",
		          "question__c": "1. I didn't experience issues in my database related to the performance of software, hardware or network.",
		          "help_text__c": "This question relates to the main database as well as the CMS connector.",
		          "options": "AgreeValues",
		          "comment_available__c": "Yes"
		        },
		        {
		          "name": "QUEST-0002",
		          "question__c": "2. The combination of the UPK \"Try It\" mode and the business processes will be sufficient documentation for me to perform my day to day activities after the upgrade is complete",
		          "help_text__c": "This question relates to the main database as well as the CMS connector.",
		          "options": "AgreeValues",
		          "comment_available__c": "Yes"
		        },
		        {
		          "name": "QUEST-0003",
		          "question__c": "3. The tests conducted during UAT and in homework were representative of the major business processes my institution will perform on a recurring basis.",
		          "help_text__c": "This question relates to the main database as well as the CMS connector.",
		          "options": "AgreeValues",
		          "comment_available__c": "Yes"
		        },
		        {
		          "name": "QUEST-0004",
		          "question__c": "4. I didn't experience issues in my database related to the performance of software, hardware or network.",
		          "help_text__c": "This question relates to the main database as well as the CMS connector.",
		          "options": "AgreeValues",
		          "comment_available__c": "Yes"
		        },
		        {
		          "name": "QUEST-0005",
		          "question__c": "5. I didn't experience issues in my database related to the performance of software, hardware or network.",
		          "help_text__c": "This question relates to the main database as well as the CMS connector.",
		          "options": "AgreeValues",
		          "comment_available__c": "Yes"
		        },
		        {
		          "name": "QUEST-0006",
		          "question__c": "6. I didn't experience issues in my database related to the performance of software, hardware or network.",
		          "help_text__c": "This question relates to the main database as well as the CMS connector.",
		          "options": "AgreeValues",
		          "comment_available__c": "Yes"
		        }
		    ]
		};

		component.set("v.pageTitle", json.Title);
		component.set("v.questions", json.questions);
	},
	handleSaveClick : function(component) {
        component.set("v.selectedQuestionnaireID", "");		
	},
	handleBackClick : function(component) {
        component.set("v.selectedQuestionnaireID", "");
	}
})
```

3. Copy the markup in the 'views/questionnaire.html' file created earlier into the 'Component' and paste between the <aura:component></aura:component> tags in the new component.

4. Change the code to the following:

```html
<aura:component >

	<!-- 1. Attributes -->
	<aura:attribute name="pageTitle" 
			type="String"
			default="Questionnaire"
			description="Title of the Questionnaires" />
	<aura:attribute name="questions" 
			type="Object[]"
			default="[]"
			description="Title of the Sections of Questionnaires" />
	<aura:attribute name="selectedQuestionnaireID"
			type="String"
			default=""
			description="ID of the Questionnaire to be opened" />

	<!-- 2. Handlers -->
 	<aura:handler name="init" value="{!this}" action="{!c.doInit}" />

	<!-- 3. Events -->
  
	<!-- 4. Methods -->
	  
	<!-- 5. Data Service Components -->  

	<!-- 6. Layout -->		
	<h2 class="slds-text-align--center slds-text-heading--large slds-m-around--large">
	  {! v.pageTitle }
	</h2>


	<!-- {% for question in section.questions %} -->
	<aura:iteration items="{!v.questions}" var="question">
            <c:Questionnaire_Answer question="{!question}" />
      	</aura:iteration>
	<!-- {% endfor %} -->

	<div class="slds-box slds-m-around_x-small">
	  <div class="slds-grid slds-wrap">
	    <div class="slds-size_2-of-3">
               <lightning:input type="checkbox" 
        	                label="I accept the terms of use and participation in this questionnaire" 
        	                name="TandCs" 
        	                value="" />
	    </div>
	    <div class="slds-size_1-of-3">
	      <div class="slds-text-align_right">
	    	<lightning:button variant="brand" 
	    			  label="Mark Complete" 
	    			  iconName="utility:answer" 
	    			  iconPosition="left" 
                                  onclick="{! c.handleSaveClick }" />
	    	<lightning:button variant="brand" 
	    			  label="Back to Questionnaires" 
	    			  iconName="utility:list" 
	    			  iconPosition="left" 
                                  onclick="{! c.handleBackClick }" />
	      </div>
	    </div>
	  </div>
	</div>

</aura:component>
```

5. Now we need to create the Answer component, so create a Lighting Component called 'Questionnaire_Answer'. 

6. Copy the markup in the answer loop section of the 'views/questionnaire.html' file created earlier into the 'Component' and paste between the <aura:component></aura:component> tags in the new component.

7. Change the code to the following:

```html
<aura:component >
	
    <!-- 1. Attributes -->
    <aura:attribute name="questionObj" type="Object" default="" 
                    description="Question and Answer" />
    <aura:attribute name="options" type="List" default="[
    {'label': 'Strongly Disagree', 'value': 'Strongly Disagree'},
    {'label': 'Disagree', 'value': 'Disagree'},
    {'label': 'Undecided', 'value': 'Undecided'},
    {'label': 'Agree', 'value': 'Agree'},
    {'label': 'Strongly Agree', 'value': 'Strongly Agree'}
    ]"/>
    <aura:attribute name="value" type="String" default=""/>
    <aura:attribute name="comments" type="String" default=""/>

    <!-- 2. Handlers -->

    <!-- 3. Events -->
  
    <!-- 4. Methods -->
	  
    <!-- 5. Data Service Components -->      
    
    
    <!-- 6. Layout -->   
    <div class="slds-box slds-theme_shade slds-m-around_large">
      <div class="slds-form slds-form_stacked">
        <fieldset class="slds-form-element">
            <div class="slds-form-element__control">
                <lightning:radioGroup aura:id="mygroup"
                                      name="qName"
                                      label="{!v.question.Name}"
                                      type="radio"
                                      options="{! v.options }"
                                      value="{! v.value }" />
            </div>
        </fieldset>
        <div class="slds-form-element">
              <label class="slds-form-element__label slds-assistive-text" for="comments">Please add any further comments</label>
              <div class="slds-form-element__control">
                  <lightning:input name="comments" value="{!v.comments}"
                                   placeholder="Please add any further comments" />
	      </div>
        </div>
      </div>
    </div>

    
</aura:component>
```

8. Now save the Questionnaire component (previously would not save).

9. Update the Lightning Component 'Questionnaire_list' as follows:

```html
	<!-- 1. Attributes -->
        ......
	<aura:attribute name="selectedQuestionnaireID"
			type="String"
			default=""
			description="ID of the Questionnaire to be opened" />
        ......

	<!-- 6. Layout -->	
	<div class="{! empty(v.selectedQuestionnaireID) ? '' : 'slds-hide' }">	

        ......
        <h2>
            <a onclick="{!c.openQuestionnaire}" class="slds-card__header-link slds-truncate" title="[object Object]">
	       <span class="slds-text-heading_small">{!questionnaire.name}</span>
	    </a>
	</h2>
        </div>
        </header>
	<div class="slds-no-flex">
	    <lightning:button onclick="{!c.openQuestionnaire}" label="Open" />
	</div>

        ......

	<!-- {% endfor %} -->
	</div>

	<div class="{! empty(v.selectedQuestionnaireID) ? 'slds-hide' : '' }">	
	<c:questionnaire selectedQuestionnaireID="{!v.selectedQuestionnaireID}" />	
	</div>

```

10. Add the following method to the 'Questionnaire_List' component to make the 'Open' buttons work.

```javascript
    },
    openQuestionnaire : function(component, event, helper) {
       component.set("v.selectedQuestionnaireID","Open");
    }
```

11. Preview the app. A single Questionnaire opens when the Open is ticked. The 'Back to Questionnaire' also works.

![](https://devinthecloud.files.wordpress.com/2017/10/questionnaire-list-comp-1.png)






