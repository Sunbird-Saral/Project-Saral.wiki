Saral App supports dynamic validation feature. As this application will be used by different states , this feature will avoid maintaining different frontend source code to customise valdation.

Dynamic validation will come from backend with regular expression, and dynamic validation is used at cell level if validation is not available at cell level then in that case result validation will be used which is used as default validation and it will also come from backend.

1. Result validation(default dynamic validation if cell level not present) 
 "resultValidation": {
                    "validate": {
                        "regExp": "[0-1]",
                        "errorMsg": "Omr result should be 1 or 0"
                    }
                },


2. Cell level validation
 "validate": {
                "regExp": "[0-1]",
                "errorMsg": "Omr result should be 1 or 0"
             }

 "validate": {
               "regExp": "[0-5]",
               "errorMsg": "Omr result should be 0 to 5"
             }

How will it be used at the cell level?
* Result OMR at cell level will be 0 or 1 if more than 1 then error message will be shown
*   Result at cell level will be 0 to 5 If more than 5 then error message will be shown
*   If the result is supposed to be between 1 to 50, if we put more than 50 then an error message will appear.
*   If the OMR result is entered wrong then we will not be able to proceed further after clicking on the Next or Submit button.




