{toc:style=disc|indent=20px}

h3. Prior to the Scan

*Materials needed for a research fetal MRI:*
* Consent form for subject
* Subject info sheet with demographic info, EDD, doctor's contact info
* $100 for subject remuneration inside an envelope
* Remuneration log for subject to sign upon receipt of the cash
* This protocol description

|| General ||
| *Coil :* Use a body coil and place as close to the fetal head as possible \\
*Patient position :* Head first supine if possible. If the patient cannot lie on their back, laying on either side is O.K. \\
*Protocol Location on MRI computer :* This protocol can be found on the Skyra under Fetal \-> "FETAL NEW USE THIS", or alternatively "Caitlin" \\ |

h3. Fetal MRI Imaging Protocol

h4. ANATOMICAL IMAGING (~30min)

|| LOCALIZER ||
| _Use standard localizer_ \\
*Sequence name:* 3_PLANE_LOC \\ |

|| SAG T2w Cervix ||
| _T2-weighted image of the cervix_ \\
*Sequence name :* CERVIX_T2_HASTE_with_prescan_ON \\
*ROI :* Coronal to mom from localizer, right click to make perpendicular, and then move the box low enough to include the cervix. No need for good fetal shot here. \\ |

|| AX/COR/SAG T2w, \~5 "sets" ||
| _A T2-weighted image with excellent gray matter/white matter contrast_ \\
*Sequence name :* T2_HASTE_4_concat_short_TR \\
*Slice thickness :* 2mm \\
*ROI :* Start with any direction and acquire \~5 sets of axial, coronal, sagittal T2's of the fetal head \\
*Slices :* Reduce the number of slices as much as possible \\
*Other settings :* Concat: 4 \\
*Artifact mitigation:* If wrap, try increasing phase oversampling to 10-25% \\
*Artifact mitigation:* If bad inhomogeneity, try increasing slice thickness to 3mm-4mm \\
*Artifact mitigation:* If noisy, increase slick thickness to 3mm or (?)\\
*Artifact mitigation:* If fetal motion, just move on with the acquisitions but know that having at least one or two sets with minimal or no motion is preferable \\ |

h4. DIFFUSION IMAGING (~10min total)

|| AX/COR DIFFUSION - Multi B-Values ||
| _Diffusion-Weighted Imaging to measure water diffusivity in the fetal brain_ \\
*Sequence name:* 15_MultiBvalueDiffusion12directions \\
*Direction :* 2-3 Axial and 2-3 Coronal depending on image quality \\
*Slices :* As few slices as possible while still covering the brain \\
*TR :* Reduce, but not below 3000 \\
*TE :* Reduce, probably 60-70 \\
slices as much as possible while including the entire brain \\
*Measurements :* 500 (default) \\
*Set Up:* If this sequence isn't saved, it's possible to add the b-values to "BRAIN_DTI_Fetal_12Dirs_b500_30Slices" \\
* Go to the Diffusion tab \\
* Under B-Values, set b-values of 0, 0, 0, 250, and 500 (12 directions each) \\
* If the result is too noisy, we can do the DTI sequence below |

|| AX/COR DIFFUSION - Alternate ||
| *Sequence name :* BRAIN_DTI_Fetal_12Dirs_b500_30Slices \\
Aside from the added b-values, all should be the same as the above sequence |

{info:title=Peak selection}
If Frequency Peak Adjustment is turned on, the computer will prompt you to select the desired signal peak
Select the peak on the right (the second peak)
This adjustment can be turned on if the scanner is not picking up the signal of the brain{info}

h4. FUNCTIONAL IMAGING (~5min for each sequence)

|| RESTING STATE ||
| _Resting state fMRI for measuring blood flow in the fetal brain_ \\
*Sequence name :* rs_fMRI_120_time_pts \\
*Direction :* Axial \\
*Thickness :* 3mm \\
*Slices :* As few as possible while covering the brain \\
*TR :* Minimize TR but don't go below 3000 \\
*Measurements :* Under the BOLD tab, measurements between 80-200 \\
*Other :* No iPAT \\
*How many? :* Acquire two if time \\
*Hi-res? :* Can try high-resolution. Onur said he would save a sequence that can be selected at higher resolution. \\
If it's not there, either Onur or Ali should set this up. After changing resolution under Resolution tab, adjust slice thickness so it's isotropic \\
*For small brains :* It may be possible to improve the image quality by... \\
* *FoV read :* Decrease to 256 \\
* *Slice Thickness :* Decrease to 2.3mm \\
* *Base Resolution :* Increase to 112 \\
* Fix Slices \\
* *TR :* Reduce \\
* *TE :* Set to 60 (the higher the better, but it affects TR) |


|| TRUFISP Body ||
| _Fast but low quality structural imaging used to supply radiologist with body images_ \\
*Sequence name :* TRUFISP_BONE \\
*Direction :* Acquire one in each direction \\
*Slices :* As many are needed to cover entire fetus, including arms and lets. Head can be cut off as we have already acquired many head images \\
Run TRUFISP_BONE_with_Prescan_ON for first series |


h4. ADDITIONAL / OPTIONAL SEQUENCES

|| Lung DTI ||
| _Lung Diffusion_ \\
*Sequence name :* Lung_DTI_Fetal_multiple_b30Slices\_ \\ |

|| Echo Planar Imaging ||
| _Structural imaging done much faster with good contrast, however you must deal with distortion_ \\
*Sequence name :* epi2d_iPAT2_brain \\ |

|| Echo Planar Imaging ||
| _Structural imaging done much faster with good contrast, however you must deal with distortion_ \\
*Sequence name :* EPI_highres_with_distortion \\ |

|| TRUFISP cine ||
| _'Video' of the fetus - the same slice imaged repeatedly over the course of a minute. Used to capture the movements of the fetus._ \\
*Sequence name :* trufisp_cine_iPAT2 \\
*ROI :* Choose a slice in the center of the fetus, probably from the  sagittal plane. \\
*Slice Thickness:* Can increase |

h3. After the Scan

For our Volunteer:
* Pay her the subject remuneration
** Have her sign the remuneration form
* Give her a copy of the signed consent form
* Help her get the images if desired from the Image Service Center

For the Hospital:
* In Synapse, you should be able to see both:
** MR-EI Fetal Neuro (this one will have the images)
** MR-EI Fetal Body (with no images)
*** The body exam is needed for the radiologist to write the body report (may be listed under the modality "SR"). If it's not there, try calling Binney 7 MRI and asking them to create it. If there is an unlinked exam without a report, may need to remind radiologists (ask Judy Estroff)

For the Lab:
* Download the data to /fileserver/fetal/raw/{code}sh /fileserver/fetal/scripts/retrieve-fetal.sh [MRN] [YYYYMMDD] MR [CaseID]{code}
* Convert the data to NIFTI so it can be processed
* Update Fetal MRI RedCap / workflow spreadsheet
* Archive the signed consent form along with info sheet in the study binder

If the petty cash has run out:
* Scan the completed remuneration log (probably five signatures)
* Email rfhelp@childrens.harvard.edu, sending the completed log and asking for a $500 voucher with the IRB protocol name/number and fund number
* Fill out the voucher and bring it to the Cashier at the Main Hospital (bring your employee ID)
* Store study cash in a lock box or locked locker