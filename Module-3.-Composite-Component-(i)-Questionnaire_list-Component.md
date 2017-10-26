Now we create 'Composite' Lightning Component to list the Questionnaires.

1. In Salesforce, create a Lighting Component called 'Questionnaire_list'. Copy the markup in the 'views/questionnaires.html' file created earlier and paste between the <aura:component></aura:component> tags in the new component.

2. Change the code to the following:

```html
<aura:component implements="force:appHostable,flexipage:availableForRecordHome,force:hasRecordId,force:lightningQuickAction" access="global" >
	

	<!-- 1. Attributes -->
	<aura:attribute name="pageTitle" 
					type="String"
					default="Questionnaires"
					description="Title of the List of Questionnaires" />
	<aura:attribute name="questionnaires" 
					type="Object[]"
					default="[]"
					description="Title of the List of Questionnaires" />

	<!-- 2. Handlers -->
 	<aura:handler name="init" value="{!this}" action="{!c.doInit}" />

	<!-- 3. Events -->
  
	<!-- 4. Methods -->
	  
	<!-- 5. Data Service Components -->  

	<!-- 6. Layout -->	

	<h2 class="slds-text-align--center slds-text-heading--large slds-m-around--large">
	  {!v.pageTitle}
	</h2>

	<!-- {% for questionnaire in questionnaires %} -->
	<aura:iteration items="{!v.questionnaires}" var="questionnaire">
		<article class="{! 'slds-card ' + questionnaire.cardtheme + ' slds-m-around--medium' }">
		  <div class="slds-card__header slds-grid">
		    <header class="slds-media slds-media_center slds-has-flexi-truncate">
		      <div class="slds-media__figure">
			    <span class="slds-icon_container slds-icon-standard-bot" title="Questionnaires Icon">
				  <lightning:icon iconName="custom:custom18" 
				  				  size="small" 
				  				  alternativeText="Questionnaires"/>
     <!-- <span class="slds-icon_container {{questionnaire.icontheme}}" title="description of icon when needed">
		<svg class="slds-icon slds-icon_small" aria-hidden="true">
		   <use xmlns:xlink="http://www.w3.org/1999/xlink" 
                        xlink:href="/assets/icons/custom-sprite/svg/symbols.svg#custom18" />
		</svg>
	   </span> -->
		        </span>
		      </div>
		      <div class="slds-media__body">
		        <h2>
		          <a href="/questionnaire.html" class="slds-card__header-link slds-truncate" title="[object Object]">
		            <span class="slds-text-heading_small">{!questionnaire.name}</span>
		          </a>
		        </h2>
		      </div>
		    </header>
		    <div class="slds-no-flex">
		    	<lightning:button label="Open" />
		    </div>
		  </div>
		  <div class="slds-card__body slds-card__body_inner">
		    <p>{!questionnaire.description__c}</p>
		    <p>{!questionnaire.answers__c} answered of {!questionnaire.questions__c}</p>
		  </div>
		  <footer class="slds-card__footer">{!questionnaire.status__c}</footer>
		</article>
	</aura:iteration>

	<!-- {% endfor %} -->

</aura:component>
```

3. Add the following Javascript code to the controller

```javascript
({
	doInit : function(component, event, helper) {


		// This data gets injected into the example.html view
		// and is accessible using double brackets:
		// e.g. {{ recordTitle }}
		var json = {
		  "pageTitle": "Questionnaires",
		  "questionnaires": [
		    {
		      "name": "UAT Evaluation",
		      "description__c": "Customer - Direct",
		      "due_date__c": "11-04-2017",
		      "status__c": "Not Started",
		      "cardtheme": "slds-theme_inverse",
		      "icontheme": "slds-icon-standard-bot",
		      "questions__c": "10",
		      "questions_mandatory__c": "8",
		      "answers__c": "6",
		      "status-theme__c" : "info"
		    },
		    {
		      "name": "Big Sky Inc Project",
		      "description__c": "Customer - Direct",
		      "due_date__c": "11-08-2017",
		      "status__c": "Not Submitted",
		      "cardtheme": "slds-theme_warning",
		      "icontheme": "slds-icon-custom-custom18",
		      "questions__c": "10",
		      "questions_mandatory__c": "8",
		      "answers__c": "6",
		      "status-theme__c" : "info"
		    },
		    {
		      "name": "Edge Communications Data Cleanse Project Evaluation",
		      "description__c": "Customer - Direct",
		      "due_date__c": "11-11-2017",
		      "status__c": "Submitted",
		      "cardtheme": "",
		      "icontheme": "slds-icon-standard-opportunity",
		      "questions__c": "10",
		      "questions_mandatory__c": "8",
		      "answers__c": "6",
		      "status-theme__c" : "success"
		    }
		  ]
		};


		component.set("v.pageTitle", json.pageTitle);
		component.set("v.questionnaires", json.questionnaires);


	}
})
```

4. Create a Lightning Application, 'Questionnaire_list_app', for test purposes with the following markup:

```html
<aura:application extends="force:slds">
	
	<c:questionnaire_list />

</aura:application>
```

5. Preview the app

![](https://devinthecloud.files.wordpress.com/2017/10/questionnaire-list-comp-1.png)






