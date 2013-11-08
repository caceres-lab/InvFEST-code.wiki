### invfest

| GRANT ALL PRIVILEGES ON `INVFEST-DB-dev`.* TO 'invfest'@'%'                                             |
| GRANT ALL PRIVILEGES ON `INVFEST-DB-PUBLIC`.* TO 'invfest'@'%'                                          |
| GRANT ALL PRIVILEGES ON `INVFEST-DB`.* TO 'invfest'@'%'                                                 |
| GRANT ALL PRIVILEGES ON `INVFEST-DB-PUBLIC-dev`.* TO 'invfest'@'%'                                      |
| GRANT ALL PRIVILEGES ON `mysql`.`proc` TO 'invfest'@'%'      

### invfestdb-lab

| GRANT SELECT ON `INVFEST-DB-PUBLIC`.* TO 'invfestdb-lab'@'%' 
| GRANT EXECUTE ON `INVFEST-DB`.* TO 'invfestdb-lab'@'%' 
| GRANT SELECT, EXECUTE ON `INVFEST-DB-dev`.* TO 'invfestdb-lab'@'%' 
| GRANT SELECT ON `INVFEST-DB`.`inversion_history` TO 'invfestdb-lab'@'%' 
| GRANT SELECT ON `INVFEST-DB`.`HsRefSeqGenes_exons` TO 'invfestdb-lab'@'%' 
| GRANT SELECT ON `INVFEST-DB`.`predictions` TO 'invfestdb-lab'@'%'  
| GRANT SELECT ON `INVFEST-DB`.`genomic_effect` TO 'invfestdb-lab'@'%'  
| GRANT SELECT ON `INVFEST-DB`.`inv_origin` TO 'invfestdb-lab'@'%'  
| GRANT SELECT ON `INVFEST-DB`.`validation` TO 'invfestdb-lab'@'%'  
| GRANT SELECT ON `INVFEST-DB`.`HsRefSeqGenes` TO 'invfestdb-lab'@'%' 
| GRANT SELECT ON `INVFEST-DB`.`researchs` TO 'invfestdb-lab'@'%' 
| GRANT SELECT ON `INVFEST-DB`.`fosmids` TO 'invfestdb-lab'@'%'  
| GRANT SELECT ON `INVFEST-DB`.`species` TO 'invfestdb-lab'@'%' 
| GRANT SELECT ON `INVFEST-DB`.`individual_research` TO 'invfestdb-lab'@'%' 
| GRANT SELECT ON `INVFEST-DB`.`cytoBand` TO 'invfestdb-lab'@'%'   
| GRANT SELECT ON `INVFEST-DB`.`population` TO 'invfestdb-lab'@'%'  
| GRANT SELECT ON `INVFEST-DB`.`inv_age` TO 'invfestdb-lab'@'%'  
| GRANT SELECT ON `INVFEST-DB`.`phenotipic_info` TO 'invfestdb-lab'@'%' 
| GRANT SELECT ON `INVFEST-DB`.`fosmids_validation` TO 'invfestdb-lab'@'%' 
| GRANT SELECT ON `INVFEST-DB`.`methods` TO 'invfestdb-lab'@'%' 
| GRANT SELECT ON `INVFEST-DB`.`individuals_detection` TO 'invfestdb-lab'@'%'    
| GRANT SELECT ON `INVFEST-DB`.`HsRefSeqGenes_introns` TO 'invfestdb-lab'@'%'  
| GRANT SELECT ON `INVFEST-DB`.`inversions` TO 'invfestdb-lab'@'%' 
| GRANT SELECT ON `INVFEST-DB`.`breakpoints` TO 'invfestdb-lab'@'%'  
| GRANT SELECT ON `INVFEST-DB`.`SD_in_BP` TO 'invfestdb-lab'@'%' 
| GRANT SELECT ON `INVFEST-DB`.`inversions_in_species` TO 'invfestdb-lab'@'%'   
| GRANT SELECT ON `INVFEST-DB`.`population_distribution` TO 'invfestdb-lab'@'%'  
| GRANT SELECT ON `INVFEST-DB`.`individuals` TO 'invfestdb-lab'@'%'  
| GRANT SELECT ON `INVFEST-DB`.`fosmids_predictions` TO 'invfestdb-lab'@'%' 
| GRANT SELECT ON `INVFEST-DB`.`rmsk` TO 'invfestdb-lab'@'%'  
| GRANT SELECT ON `INVFEST-DB`.`seg_dups` TO 'invfestdb-lab'@'%'  
| GRANT SELECT ON `INVFEST-DB`.`phenotipic_effect` TO 'invfestdb-lab'@'%'   
| GRANT EXECUTE ON PROCEDURE `INVFEST-DB`.`inv_frequency` TO 'invfestdb-lab'@'%'      
| GRANT EXECUTE ON PROCEDURE `INVFEST-DB-dev`.`inv_frequency` TO 'invfestdb-lab'@'%'             