# Dockur Terraform Stack
Reworked main.tf and terraform.tfvars that define the dockur stack: docker provider, student-prefixed networks, gitea and apache service containers, two Windows VM containers (win11 and win2025) with /dev/kvm and /dev/net/tun devices, CAP_NET_ADMIN, /storage volumes, distinct rdp_port and viewer_port, and the windows_containers output. terraform init and terraform validate pass locally.

<img width="470" height="39" alt="image" src="https://github.com/user-attachments/assets/3aaf9835-3343-4bfa-a850-eae920ac9dcc" /> <br>
<img width="321" height="131" alt="image" src="https://github.com/user-attachments/assets/feebe6e4-a6ea-406e-9b14-9237bc51cb3e" /> <br>
<img width="488" height="371" alt="image" src="https://github.com/user-attachments/assets/a88c4070-81d6-4cb8-a7a7-978955328dd4" />

- This shows the docker stack (with /dev/kvm, and /dev/net/tun), and the configuration being validated

# Workflow, Runner, and Pipeline
Private GitHub repo on branch cicd-enterprise with .github/workflows/cicd.yml, a registered self-hosted runner (label local) on the lab host, the service-images.yaml manifest, policies/check.sh, tests/smoke.sh, and ci/github-services.tfvars. The check job runs fmt, init, validate, plan, and policy on ubuntu-latest; services-test applies and destroys gitea and apache on ubuntu-latest; deploy runs gated apply and smoke on [self-hosted, local] with clean: false. PR runs check only; push runs deploy behind the enterprise-build environment approval gate.

<img width="796" height="29" alt="image" src="https://github.com/user-attachments/assets/43054b41-fd62-4c3c-bc55-c27256923771" />
<img width="770" height="381" alt="image" src="https://github.com/user-attachments/assets/6197b2a2-cf80-43dc-bf8f-1db5d4a8bf06" />
<img width="596" height="551" alt="image" src="https://github.com/user-attachments/assets/2f4fadbe-d824-4502-a273-758f3f7fde47" />
<img width="358" height="212" alt="image" src="https://github.com/user-attachments/assets/b8e10c59-d8ea-464a-b83b-e2d3cb561b0b" />

- These are of the Runner being set up, the check job being pushed with all checks green, and the runner being seen in github

# Red Runs, Policy Log, and Green Run
Evidence of the ladder of runs: the broken-config run whose fmt, validate, and plan stages pass while the policy stage fails with named violations, at least one other red run (formatting, validation, queued-forever runner, or sabotage) with the failed-step log visible, and the final green run through approval and smoke tests with boot or service evidence attached.

<img width="850" height="299" alt="image" src="https://github.com/user-attachments/assets/9cbe42c4-6ac8-441a-baa3-350302099505" />
<img width="842" height="270" alt="image" src="https://github.com/user-attachments/assets/e885681f-ab25-420c-b6ba-0e21da6d2fef" />
<img width="392" height="680" alt="image" src="https://github.com/user-attachments/assets/bd5e16e0-b2b7-4d0a-b681-fcd9c509fdc4" />
<img width="754" height="112" alt="image" src="https://github.com/user-attachments/assets/c21c3f06-dede-4b77-aa27-1bee880f754b" />

https://github.com/Michaelfoop/sys350-cicd-enterprise/actions/runs/42943159538
https://github.com/Michaelfoop/sys350-cicd-enterprise/actions/runs/42856662785
https://github.com/Michaelfoop/sys350-cicd-enterprise/actions/runs/42858536758
https://github.com/Michaelfoop/sys350-cicd-enterprise/actions/runs/42945038429

- This shows evidence of ladder runs, like broken configs that passed the fmt, validate, and plan stages, a red run with a failed-step log, and a final green run through approval and smoek tests

# Writing Quality and Sabotage Reflection
The repository README or journal entries and the sabotage reflection (three to five sentences) demonstrate correct grammar, proper punctuation, accurate spelling, consistent capitalization of technical terms (Terraform, HCL, Docker, GitHub Actions, qcow2, dockur, KVM, RDP), clear and concise sentence structure, logical organization, and a professional tone appropriate for a technical audience.


- I made a prediction about a new push with some faults in it. "I think maybe the apply will turn red maybe. either that or policy tests, since those 2 are the most likely to fail or become red"
<img width="287" height="356" alt="image" src="https://github.com/user-attachments/assets/3f23a133-44c8-4ef6-af86-979d8f6f2046" />
<img width="766" height="84" alt="image" src="https://github.com/user-attachments/assets/fb49a086-5cd4-4bc8-8e3a-86206f0e61b5" />

- As I can see, I was half right. It wasn't the policy tests, but the validation that failed. Also the cleanup has an X on it


Job | What turned red | Why
| -- | -- | -- |
check | Validate | This is the catch. Formatting passed because we ran terraform fmt, then validate saw an argument the Docker provider doesn’t have. The error should say “Unsupported argument … stop_grace_period”.
services-test | Apply test services | This job doesn’t wait for check, so it ran at the same time on GitHub’s machine. Before Terraform can apply anything, it has to read main.tf, so it tripped on the same bad line. Nothing got created.
services-test | Cleanup | Cleanup runs terraform destroy, which reads main.tf too, so it hit the same error. There was nothing to clean up anyway, since Apply never created anything.
deploy | never ran | It needs: check and services-test to pass. They didn’t, so it never reached your server or your Windows VMs.
