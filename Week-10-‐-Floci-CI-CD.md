# Project Files and Lab Branch (Lesson 2)
main.tf, site/, lambda/, and .gitignore committed on the cicd-floci branch of the student's GitHub repository

# Terraform Configuration Against floci (Lesson 2)
main,tf targets floci through the provider endpoints block and prefixes every resource name with var.student_name

# First Workflow: fmt, init, validate (Lesson 3)
.github/workflows/cicd.yml with the five check steps, triggered by pushes and pull requests against cicd-floci

# Branch Filters: The Run That Never Starts (Lesson 3)
Shows that only pushes to cicd-floci start a run and states what push.branches and pull_request.branches each read

# Red Log Reading: Beats 1 and 2 (Lesson 3)
Breaks formatting and an undeclared variable on purpose, reads each red log down to the error line, and fixes both

# floci in the Pipeline and Saved Plans (Lesson 4)
Starts floci with a docker run step that waits for health, writes a saved plan file, and reads the STS error from the missing skip flag (Beat 3)

# Apply, Verify, and Destroy (Lesson 5)
Deploys the saved plan, proves the deployment, and tears it down, with the apply-side steps gated on the push event

# Step Ordering and the Env Block (Lesson 5, Beats 4 and 5)
Shows the dependency between the zip build and Apply, and keeps the run's environment variables in the job-level env block

# Pull Requests and Gating (Lesson 6)
Opens a feature branch off cicd-floci, reads the plan-only pull request run, and merges to trigger the deploying run

# Deliverables (Lesson 7)
Repo URL on branch cicd-floci, one red run screenshot, the final green run screenshot, and a short reflection