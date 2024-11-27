# Pascal resting-state fMRI internship

## Literature

https://www.sciencedirect.com/science/article/pii/S1053811921005590?via%3Dihub

## Data organization

cd /MRI/Linus/20230704/

/MRI/Linus/20230704/mac_1003 - anatomical T1 and T2

/MRI/Linus/20230704/mac_1004 - functional before injection (runs 1 - 6)

/MRI/Linus/20230704/mac_1005 - functional after injection (runs 7 - 10)


## All histograms

Linus20230704 3mm smoothing: /MRI/Linus_analysis/3mm_smoothing/Linus_20230704/histograms

Linus20230704 no smoothing: /MRI/Linus_analysis/no_smoothing/Linus_20230704/histograms

Linus20131015 3mm smoothing and no smoothing: /MRI/Tests/afniproc_tests/test_01_blur_3mm/histograms

## important links
 afni docs: https://afni.nimh.nih.gov/pub/dist/doc/htmldoc/nonhuman/macaque_demos/demo_rest_fmri.html
 afni message board: https://discuss.afni.nimh.nih.gov/search?q=correlation


## 20240205 first steps - create anatomical NIFTI T1

Start with /MRI/Linus/20230704/mac_1003/dicom/0101 - average of 3 T1-weighted scans

https://github.com/rordenlab/dcm2niix?tab=readme-ov-file

- it seems dcm2niix is indeed already included in afni, command: 
```dcm2niix_afni```

- dataset mac1003 0101 was converted into nifti format


## 20240206 AFNI NHP resting-state tutorial

https://afni.nimh.nih.gov/pub/dist/doc/htmldoc/nonhuman/macaque_demos/demo_rest_fmri.html

- afni scripts ask for NMT v2.1 but I can only install NMT v2.0, so we modified one script as a test to see if that solves the problem

- script finished running (approx. 4.5 hours), whether it was successful or not will be determined by comparison to QC (I think)

- further analysis tomorrow


## 20240207 AFNI NHP resting-state tutorial

- other scripts ran, seemingly successful, no further modifications were neccesary


## 20240208 AFNI NHP resting-state tutorial

- init_qc_00_overlap_unip_obase.jpg shows some parts of the brain are not properly aligned. From what I read on the forums, it seems init_qc_00 in general is a file that provides information on the initial overlap of the base (NMT template) and the subject *before* alignment. Therefore it seems there is nothing to worry about, as long as the alignment is good in later QC images.

- Commands to Flip and rotate the nifti files:
    -```3dLRflip``` 
    -```3drotate``` --> This command will convert the nifti into a BRIK file in the process of rotating
    - format is weird (cut off by a window tilted 45 degrees), maybe due to the conversion from BRIK to Nifti and back 

- Convert from BRIK to Nifti: ```3dAFNItoNIFTI```


## 20240209 AFNI NHP create anatomical NIFTI T1

- apparently the problem with the cut-off is because the stacked slices are contained in a virtual box. If you rotate the slices inside the box you can hit the edges, which leads to a cut-off (at least that is how chatgpt explained it)

- i tried a lot of different rotations, rotation methods (-origin and -points as options of ```3drotate```) and commands (```3dresample```,```3drefit```), none coud bring the desired results so far

IK solution: ```3drotate -prefix anat.nii -rotate 90R 0 0 -zpad 100 0101_Arithmetic_Mean_20230704063112_101.nii```
when you specify .nii as output it will use nifti


## 20240212 AFNI NHP resting-state mac_103 0101

- ran ```@animal_warper``` on our first dataset. Alignment and skullstripping work to some degree, but show some problems. 

- full command: 
- ``` @animal_warper 											\
	-input Documents/nifti_data/correct_orientation_no_cutoff_amean_0101.nii 								                        \
	-input_abbrev 0101_anat														                                                    \
	-base /MRI/MACAQUE_DEMO_REST/MACAQUE_DEMO_REST/NMT_v2.0_sym/NMT_v2.0_sym_05mm/NMT_v2.0_sym_05mm_SS.nii.gz 				        \
	-base_abbrev NMT2															                                                    \
	-atlas_followers /MRI/MACAQUE_DEMO_REST/MACAQUE_DEMO_REST/NMT_v2.0_sym/NMT_v2.0_sym_05mm/CHARM_in_NMT_v2.0_sym_05mm.nii.gz 	    \
	/MRI/MACAQUE_DEMO_REST/MACAQUE_DEMO_REST/NMT_v2.0_sym/NMT_v2.0_sym_05mm/D99_atlas_in_NMT_v2.0_sym_05mm.nii.gz 			        \
	-atlas_abbrevs CHARM D99														                                                \
	-seg_followers /MRI/MACAQUE_DEMO_REST/MACAQUE_DEMO_REST/NMT_v2.0_sym/NMT_v2.0_sym_05mm/NMT_v2.0_sym_05mm_segmentation.nii.gz	\
	-seg_abbrevs SEG															                                                    \
	-skullstrip /MRI/MACAQUE_DEMO_REST/MACAQUE_DEMO_REST/NMT_v2.0_sym/NMT_v2.0_sym_05mm/NMT_v2.0_sym_05mm_brainmask.nii.gz 		    \
	-outdir Documents/skullstrip_alignment_0101_test 											                                    \
	-ok_to_exist```
    
    
## 20240213 AFNI NHP resting-state mac_103 0101

- Trying to find out how to stop the script after skullstripping, to correct it manually

- There seems to be no integrated option to stop the script after skull stripping, the only way would be to stop the script manually after the skullstripped nifti files are generated in the outdir folder

- There is a command called ```3dSkullStrip``` which performs only skull stripping. I used this command but it performs considerably worse than the skullstripping of ```@animal_warper```

- I now made another run of the animal_warper on the same data and stopped it manually after the first skullstripped file and mask overlay were generated. It can be resumed as long as the terminal is not closed


IK: you can pause the script like that:
```
#! /bin/tcsh -f
#
#   Pausing during a script
#
echo "\n\n\n\n"
echo "press <Enter> to continue."
echo -n "->"
set go_on = ( $< )
echo "\n OK, you're continuing...\n"
# exit
```

```source /etc/environment```

https://andysbrainbook.readthedocs.io/en/latest/OpenScience/OS/BIDS_Overview.html

## 20240214 AFNI NHP resting-state mac_103 0102


- Fun Fact: Terminating ```@animal_warper``` shortly after the skullstripping is complete leads to the file "D99_atlas_in_NMT_v2.0_sym_05mm.nii.gz" getting overwritten, so it no longer contains any data

- running ```@animal_warper``` for 0102 with the chambers manually removed lead to horrible alignment and skullstripping. Im going to run it again with ```-@Align_Centers``` before 

## 20240215 AFNI NHP resting-state mac_103 0102

- ```@Align_Centers``` did not help. Now running 0101 with the chambers manually removed to see if the problem is with the removed chambers or with the dataset of 0102

- 0101 without chambers ran well, but with some skull left over. This suggests that dataset 0102 as it is right now has a problem, which is not the manual removal of the chambers, that negatively impacts the skullstripping 

## 20240216 AFNI NHP resting-state mac_103 0101

- tried different things with ```3dskullstrip```, ```Noisyskullstrip``` and ```3dresample``` but it looks like I will have to strip the leftover skull on the brain manually 


## 20240219 AFNI NHP resting-state mac_103 0101

- I tried removing the outline of the chambers as well. Originally, they were not removed manually. It made the skullstripping much worse, leading to large chuncks of the brain not being recognized. It still seems that the best way would be to manually remove the leftover skull, which I will start today.

## 20240220 AFNI NHP resting-state mac_103 0101

- finished manual skullstripping

- looking up if there is a way to automize the creation of BIDS directory structure in AFNI

- ```afni_proc.py``` needs 2 datasets, one anatomical NIFTI and one functional NIFTI file 

## 20240226 dcm2bids

- I was sick since Wednesday (21.02.2024) and only worked on getting familiar with the BIDS strucutre 

- started working on dcm2bids, tutorial finished

## 20240227 dcm2bids

- started to bidsify our data, but I don't understand which datasets belong together

- i looked through the seriesinfo in the MRI directory and found some information, but i am not sure which anatomical scan i should match the fMRI to (my guess 0101 or 0102). I also do not know what scans with the name of pd_tse_inplane* are supposed to be. 

- stripping the parts of the skull that were left over before skullstripping leads to bad skullstripping 

- MRI localizer: s short scan that is used to determine the neccessary positioning of the experimental imaging scans 

- MRI inplane: imaging multiple times in the same plane or slice to get high resolution anatomical images 

- MRI PAT2 scan: decreases imaging time by the factor of 2

- ep2d: EPI scan in a 2-dimensional plane; scanners aquires multiple 2-dimensional scans along an axis (saggital, coronal, axial) with EPI 

- B0 map or fieldmap: a map of inhomogenities in the magnetic field used to record e.g. BOLD signals, it allows for correction of possibly imprecise recordings since it lets you account for known inhomogenities

## 20240228 dcm2bids

https://bids-specification.readthedocs.io/en/stable/longitudinal-and-multi-site-studies.html

- successfully transformed our data into the BIDS structure

## 20240229 mac_1003 0102

- trying to figure out why skullstripping does not work for 0102

## 20240301 dcm2bids

- dcm2bids anat is not supposed to have "run01" and so on in its file names in our case (since they are all anats are different from each other and run01 creates the impression they have the same properties and are just repititions), so I fixed that

- the command ```dcm2bids``` does not automatically overwrite the files stored in the tmp directory. you have to specify ```dcm2bids --force_dcm2bids``` for it to overwrite existing tmp files 

## 20240304 dcm2bids and scripts for MRI analysis

- final minor modifications on the dcm2bids structure

- dcm2bids entities work in key-label pairs (format: key-label), the label can only contain alphanumericals, nothing else (no -, _, etc.)

- modified the aw macaque demo script to run for our data. It seems to work but I forgot to rotate the bidsifyed data, so I have to run it again to see if the skullstripping actually works
    
## 20240305 macaque demo script modification

- rerunning the modified script with rotated data

- it seems that the scripts only allow for the specification of one anat file 

- need to check if cmass makes a difference tomorrow because of warning from script: run_20_ap_vox

## 20240306 macaque demo script modification

- results from yesterday seem generally fine, continuing with other scripts 

- had to make a change and rerun all the scripts 

## 20240307 macaque demo script modification

- all the scripts ran 

- run_30_pp_roi made some problems because for some reason it could not find the matplotlib package anymore. This is an only slightly modified version of the macaque demo script (where it worked). I installed matplotlib in the dcm2bids environment using conda and now it works when run from the dcm2bids env 

- currently reading up on afni_proc.py to see how I can improve upon the current analysis 

## 20240308 macaque demo script modification

- functional nifti files were not rotated, might have caused a problem 

## 20240311 macaque demo script modification

- data analysis with the scripts did not work well because the files were rotated, but there is still a problem with the rotated files. EPI and anat are not properly aligned like they are in the demo. pieces of the rotated func series were cut off due to rotation, maybe fixing that will yield better results 

- rotated the func series with MRIcroGL, this avoids the cutoff. Ran the scripts again over night

## 20240312 macaque demo script modification

- Results look much better, epi and anat are now properly aligned and the average of all func series now shows the expected structures as well. final epi also has no cutoff 

- seed-based correlation analysis: it determines the connectivity of the seed to the rest of the brain; the seed is essentially a collection of voxels (can be seen as a ROI as well)

- 3dresample: used to change the header information of a nifti file to how it is actually displayed in afni (this is not always the case since some scanners are adjusted to humans but animals are positioned differently in the scanner)

- 3drefit: used to change the displayed orientation of a nifti file 

- when changing the orientation of a file: dont use 3drotate. instead, first change header information with 3dresample and then change displayed orientation with 3drefit 

- 3drotate should not be used because it resamples the data to rotate it, but at this stage it is better not to change the data 

## 20240313 macaque demo script modification

- currently we get a correlation matrix that does not seem to differentiate between hemispheres, but when looking at the provided QC of the macaque demo, it should --> needs to be fixed for analysis

- we are using an old afni version (20.3.01) and one of the options of the demo scripts (-allow_roi_zeros) does not work, probably because of the version. I tried to update and it downloaded, but it did not change the afni version. Possibly because the afni executable is owned by root 

- I managed to update my local afni instance. when giving the update command I have to specify which directory should be updated. I think thats because the root dir has an afni instance as well and for some reason that is found by the update command even when i execute the update command from /usr/local/bin/abin. Working command: ```sudo tcsh @update.afni.binaries -bindir /usr/local/bin/abin```

## 20240314 macaque demo script modification

- yesterday I also updated the afni instance in the root directory since i ran the command as sudo 

- I could now download the NMT_v2.1, which was a problem in the first week of the lab rotation. 

- I ran the macaque demo again because i discovered that it did not produce a correlation matrix the first time. The results of the second run all look werid so im running it again after the afni update and with the new NMT_v2.1

## 20240315 macaque demo script modification

- results look good. The downloaded QC folders dont contain all QC indormation that the scripts create, but the ones that are contain are largely identical.

- started writing a tcsh script for reorienting nifit files. At the moment it still has some problems, the biggest one being that it puts all reoriented image in the same folder. That means same file names cant occur in there

## 20240315 macaque demo script modification

- all QC from the demo look good. Correlation matrix is separated into CR and CL

- now running the mac demo scripts with our data again 

## 20240320 macaque demo script modification

- ran Linus_20131015, results look good but still only very little correlation

- files labeled "errts" are the final epis, they are cleaned up epis (e.g. without motion) 

## 20240320 macaque demo script modification

- sub-03 and sub-032309 both show correlations similar to Linus, meaning there is very little correlation overall. As an example, Linus and both of the demo subjects show very little to no correlation in V1

- ran Linus_20131015 again but this time with blur of 4mm. Lead to a lot more correlation, as expected, but might be to high of a blur

## 20240321 macaque demo script modification

- ran Linus_20131015 with 2mm blur, correlation is less than 4mm blur, as expected 

- you first have to specify in ```-blocks of``` ```afni_proc.py``` if you want a blur, then specify the size with ```-blur_size```

- extracted correlation coefficients from .netcc files of the /data_30_pp_roi directory and plotted them in histograms using python. saved to /MRI/dcm2bids_Linus_refit_copy/histograms

- histograms were split into: CL only, CR only, CL-CR homotopic only and CL-CR non-homotopic only

- plots smoothing vs. no smoothing Linus20131015: /MRI/Tests/afniproc_tests/test_01_blur_4mm/Histograms/
- plots Linus20230704: /MRI/dcm2bids_Linus_refit_copy/Linus_20230704/histograms

## 20240402

- created histograms for 2mm and 3mm blur

- commenting code, organizing files, etc. 

## 20240403 testing for significance

- running resting state data with 3mm blur to see if it improves

- wrote python script to test for significance predrug vs. postdrug non-smoothed using paired t-test. Matrix was split like it was for the histograms 

## 20240404 testing for significance

- wrote a script to test for significance predrug vs postdrug 3mm smoothing using a paired t-test. Matrix was split like it was for the histograms. All results show significant decrease after applying the drug 

- potentially finished setting up github, modified the scripts, tested them, added readme file

## 20240405 finishing up 

- last day

- fixing small errors in the readme file 

- created plots that show both predrug and postdrug correlations as two different histograms in the same plot for better visualization 