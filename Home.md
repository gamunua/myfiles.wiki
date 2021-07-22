 
INSERT INTO gen_error_code (module_code, 
                           error_code, 
                           error_warning_ind, 
                           error_description, 
                           created_by, 
                           created_date, 
                           last_modified_by, 
                           last_modified_date, 
                           subscriber_code)
                           select module_code, 
                           'REG10075', 
                           error_warning_ind, 
                           'Address 1 is Invalid.', 
                           created_by, 
                           created_date, 
                           last_modified_by, 
                           last_modified_date, 
                           subscriber_code from  gen_error_code  WHERE ERROR_CODE ='LDMGT067' ;
                           
                           INSERT INTO gen_error_code (module_code, 
                           error_code, 
                           error_warning_ind, 
                           error_description, 
                           created_by, 
                           created_date, 
                           last_modified_by, 
                           last_modified_date, 
                           subscriber_code)
                           select module_code, 
                           'REG10076', 
                           error_warning_ind, 
                           'Address 2 is Invalid.', 
                           created_by, 
                           created_date, 
                           last_modified_by, 
                           last_modified_date, 
                           subscriber_code from  gen_error_code  WHERE ERROR_CODE ='LDMGT067' ;
                           
                            INSERT INTO gen_error_code (module_code, 
                           error_code, 
                           error_warning_ind, 
                           error_description, 
                           created_by, 
                           created_date, 
                           last_modified_by, 
                           last_modified_date, 
                           subscriber_code)
                           select module_code, 
                           'REG10077', 
                           error_warning_ind, 
                           'Address 3 is Invalid.', 
                           created_by, 
                           created_date, 
                           last_modified_by, 
                           last_modified_date, 
                           subscriber_code from  gen_error_code  WHERE ERROR_CODE ='LDMGT067' ;
                           
                            
