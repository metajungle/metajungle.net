SQL commands
============
type: draft
NOT posted: 2013-10-30

// change definition of a column 
ALTER TABLE lessons_answer MODIFY explanation longtext;

// rename column 
ALTER TABLE lessons_answer CHANGE correctness correct bool [AFTER colname];

// rename table
RENAME TABLE lessons_emailverify to bslprofile_emailverificationcode; 

// add column
ALTER TABLE lessons_question ADD COLUMN position integer AFTER hint;

// drop column
ALTER TABLE lessons_question DROP COLUMN position;

BEGIN;
ALTER TABLE lessons_question ADD COLUMN lesson_id integer AFTER study_id;
UPDATE lessons_question SET lesson_id=0;
ALTER TABLE lessons_question MODIFY lesson_id integer NOT NULL;
COMMIT;

// reset the auto increment value to current largest value in the auto increment column + 1.
ALTER TABLE tablename AUTO_INCREMENT = 1; 

// empties the named table
TRUNCATE TABLE [table]; 

// insert values into table 
INSERT INTO tablename (a,b,c) VALUES(1,2);