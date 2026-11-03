# Project Files and Lab Branch (Lesson 2)
main.tf, site/, lambda/, and .gitignore committed on the cicd-floci branch of the student's GitHub repository

<img width="395" height="188" alt="image" src="https://github.com/user-attachments/assets/dfae9ff1-a2c5-4d02-93e3-cf2cf43cb702" />
<img width="508" height="239" alt="image" src="https://github.com/user-attachments/assets/44614449-084d-4242-a14a-ee8ae441eaa1" />

# Terraform Configuration Against floci (Lesson 2)
main,tf targets floci through the provider endpoints block and prefixes every resource name with var.student_name

<img width="344" height="416" alt="image" src="https://github.com/user-attachments/assets/a97a9020-230d-4685-ad51-280d235b9c47" />
<img width="490" height="132" alt="image" src="https://github.com/user-attachments/assets/6c607195-3bd9-4484-b797-0e5c15b557c7" />


# First Workflow: fmt, init, validate (Lesson 3)
.github/workflows/cicd.yml with the five check steps, triggered by pushes and pull requests against cicd-floci

<img width="547" height="377" alt="image" src="https://github.com/user-attachments/assets/805ff30d-4d21-47ce-ac69-490aa8659f18" />


# Branch Filters: The Run That Never Starts (Lesson 3)
Shows that only pushes to cicd-floci start a run and states what push.branches and pull_request.branches each read

<img width="586" height="131" alt="image" src="https://github.com/user-attachments/assets/955b2173-4476-4e10-944b-b12ad95f5e4f" />
<img width="598" height="524" alt="Screenshot 2026-11-02 172516" src="https://github.com/user-attachments/assets/6b7a2af1-7c34-4ae3-a55f-89789c9c9038" />

# Red Log Reading: Beats 1 and 2 (Lesson 3)
Breaks formatting and an undeclared variable on purpose, reads each red log down to the error line, and fixes both

<img width="345" height="168" alt="image" src="https://github.com/user-attachments/assets/74ecadc8-0009-464a-a9ef-d6190b66b0d6" />
<img width="346" height="164" alt="image" src="https://github.com/user-attachments/assets/2397e70f-1614-4086-865a-4f7c4ee5a9c4" />
<img width="354" height="174" alt="image" src="https://github.com/user-attachments/assets/67f24f3b-bd4b-4cae-a846-43cdb50e55c1" />
<img width="347" height="161" alt="image" src="https://github.com/user-attachments/assets/a76fce47-0074-4545-9e33-1ad0ca24b5a0" />


# floci in the Pipeline and Saved Plans (Lesson 4)
Starts floci with a docker run step that waits for health, writes a saved plan file, and reads the STS error from the missing skip flag (Beat 3)

<img width="351" height="165" alt="image" src="https://github.com/user-attachments/assets/0f7fa922-44b9-4ee8-a1d6-d67013a4e9d1" />
<img width="362" height="77" alt="image" src="https://github.com/user-attachments/assets/ba6f0e48-02fc-4c9e-ba92-649dcb37d3e0" />
<img width="325" height="238" alt="image" src="https://github.com/user-attachments/assets/6eb1a002-4eca-4691-b0c0-52f87cdb5b31" />

skip deleted

<img width="424" height="55" alt="image" src="https://github.com/user-attachments/assets/b6819705-eaf5-4042-8ef6-64f7487c7ffc" />
<img width="353" height="171" alt="image" src="https://github.com/user-attachments/assets/967c885e-6d9a-42c5-a545-6a8b22067f82" />
<img width="366" height="107" alt="image" src="https://github.com/user-attachments/assets/a6641696-df42-49e3-b3ba-dfc348b569c8" />


# Apply, Verify, and Destroy (Lesson 5)
Deploys the saved plan, proves the deployment, and tears it down, with the apply-side steps gated on the push event

<img width="350" height="162" alt="image" src="https://github.com/user-attachments/assets/1f19124f-3099-42bd-86af-e54b9bbf1b4f" />
<img width="377" height="457" alt="image" src="https://github.com/user-attachments/assets/16d93a91-aaeb-4f62-9996-f3980c22e36d" />


# Step Ordering and the Env Block (Lesson 5, Beats 4 and 5)
Shows the dependency between the zip build and Apply, and keeps the run's environment variables in the job-level env block

<img width="348" height="127" alt="image" src="https://github.com/user-attachments/assets/14b350f9-c40e-44cd-b99f-126ed96f6fea" />
<img width="370" height="189" alt="image" src="https://github.com/user-attachments/assets/e914f639-1aa9-4f6f-a640-b85c4b8a03ed" />
<img width="353" height="166" alt="image" src="https://github.com/user-attachments/assets/649eb8ab-01ac-4c8d-b026-acb0c43253dd" />
<img width="383" height="121" alt="image" src="https://github.com/user-attachments/assets/46942aee-c1c9-4409-8113-97c214ff60ea" />

# Pull Requests and Gating (Lesson 6)
Opens a feature branch off cicd-floci, reads the plan-only pull request run, and merges to trigger the deploying run

<img width="495" height="127" alt="image" src="https://github.com/user-attachments/assets/7fa6ccd2-a954-42aa-aff9-7ddb4dfdc53d" />
<img width="492" height="472" alt="image" src="https://github.com/user-attachments/assets/90bb3c5f-7f65-46df-bd27-049bc2f0c3c4" />
<img width="377" height="230" alt="image" src="https://github.com/user-attachments/assets/76107476-5a7d-46a2-b9b6-24ad84e27cc1" />
<img width="350" height="186" alt="image" src="https://github.com/user-attachments/assets/81c26b0f-76e6-4545-887f-a6617f50decb" />
<img width="448" height="62" alt="image" src="https://github.com/user-attachments/assets/cff56bcf-aa69-4954-81e6-4cd9f2f88cdf" />
<img width="381" height="463" alt="image" src="https://github.com/user-attachments/assets/48ea4108-3e13-4465-9f2d-9c20f2fe3a75" />


# Deliverables (Lesson 7)
Repo URL on branch cicd-floci, one red run screenshot, the final green run screenshot, and a short reflection

https://github.com/AlanK23/Sec-350-01/tree/cicd-floci 

<img width="337" height="129" alt="image" src="https://github.com/user-attachments/assets/bcf33042-e8ee-4de1-9c4a-be0ed1a04643" />
<img width="380" height="445" alt="image" src="https://github.com/user-attachments/assets/ac23bf0e-4ea5-4ec8-8a27-ab02173a989b" />
<img width="338" height="124" alt="image" src="https://github.com/user-attachments/assets/dbdb883a-004a-43d4-928f-3f15d11f0af2" />
<img width="384" height="517" alt="image" src="https://github.com/user-attachments/assets/2c98aaa4-da60-4ac1-8626-58ed2266a661" />

---

This was an interesting lab. It showed me how to see if configuration files can break and it can show what part of the file breaks which is real cool. I got to understand where to see failed github pushes and look through to examine the cause of fail, and then ultimately revert the push and push a fixed version
