https://www.servicenowguru.com/scripting/client-scripts-scripting/button-colors-icons/?utm_source=SNGuru+Mailing+List&utm_campaign=1b691fecb8-RSS_EMAIL_CAMPAIGN&utm_medium=email&utm_term=0_a3ffd7de4a-1b691fecb8-82391433

function onLoad() {
    //Change the color of the 'Approve' button to green
    transformButton('approve', '#77FF77', 'white', 'icon-workflow-approved');
    //Change the color of the 'Reject' button to red
    transformButton('reject', '#FF0022', 'white', 'icon-workflow-rejected');
}

function transformButton(buttonID, buttonBackgroundColor, buttonTextColor, buttonIconName) {
    try{
        //Find the button(s) by ID and change the background color
        $$('button[id=' + buttonID + ']').each(function(elmt) {
            elmt.style.backgroundColor = buttonBackgroundColor;
            if(buttonTextColor){
                elmt.style.color = buttonTextColor;
            }
            if(buttonIconName){
                elmt.addClassName(buttonIconName);
                //Add some spacing between the icon and button label
                elmt.innerHTML = ' ' + elmt.innerHTML;
            }
        });
    }catch(e){}
}



https://styleguide.service-now.com/styles/styleguide/guidelines_-_icons.html
