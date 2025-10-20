@startuml
title Consolidated Integration Process (Proxy / Adapter / TMF)

start
:Start (Email / MS Teams Request);
:Intake & Log (ESB);
:Collect Specs (T16, OAS, Diagrams);

if (Specs Complete?) then (Yes)
else (No)
  :Draft Missing Source Spec (ESB);
  :Confirm Draft Spec (Source + Destination + ESB);
endif

:Firewall / Security Check;

partition "Type Decision" {
  if (Integration Type?) then (Proxy)
    partition "Proxy" {
      :Validate Connectivity;
      :Configure Proxy Endpoint;
      :Basic Smoke Test;
      :Proxy Deliverables (Config + Spec Summary);
      -> Deliver;
    }
  elseif (Integration Type?) then (Adapter)
    partition "Adapter" {
      :Parameter & Data Mapping\nSLA: 1–20=1d; 20–50=3d; >50=Discuss;
      :Error Code Mapping;
      :Complete AD Excel Form;
      :Prepare Revised Spec;
      :Adapter Deliverables (Spec + Mapping + Config Inputs);
      -> Deliver;
    }
  else (TMF)
    partition "TMF" {
      :Review Legacy vs TMF Specs + UI + Workflow;
      :Clarification Meeting;
      :Map Legacy Fields to TMF;
      if (Extended Fields Needed?) then (Yes)
        :Add Extensions (Data Dict + GitHub Schema);
      endif
      :Generate OAS (Standard or Extended);
      :Notify DE (DB/Collections);
      :Notify Dev (Generate D03);
      :TMF Deliverables (OAS + Data Dict + D03);
      -> Deliver;
    }
  endif
}

:Deliver Spec + OAS + Configs (DONE);

note right
ESB can add TMF Extensions directly
Destination-only path: Draft Source Spec
First-pass only; no change requests
end note

stop
@enduml
