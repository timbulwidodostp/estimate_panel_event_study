# Olah Data Semarang
# WhatsApp : +6285227746673
# IG : @olahdatasemarang_
# Estimate Panel Event Study Use estimate_panel_event_study (EventStudy) With (In) R Software
install.packages("EventStudy")
install.packages("tibble")
install.packages("sandwich")
library("sandwich")
library("tibble")
library("EventStudy")
# Estimate Panel Event Study Use estimate_panel_event_study (EventStudy) With (In) R Software
estimate_panel_event_study = read.csv("https://raw.githubusercontent.com/timbulwidodostp/estimate_panel_event_study/main/estimate_panel_event_study/estimate_panel_event_study.csv",sep = ";")
estimate_panel_event_study <- PanelEventStudyTask$new(panel_data = estimate_panel_event_study, unit_id = 
"unit_id", time_id = "time_id", outcome = "outcome", treatment = "treatment", treatment_time = "treatment_time")
estimate_panel_event_study <- estimate_panel_event_study(estimate_panel_event_study, method = "dynamic_twfe", leads = 20, lags = 20, base_period = -1)
estimate_panel_event_study$results$coefficients
# Estimate Panel Event Study Use estimate_panel_event_study (EventStudy) With (In) R Software
# Olah Data Semarang
# WhatsApp : +6285227746673
# IG : @olahdatasemarang_
# Finished