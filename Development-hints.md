# Development instructions

## buttons that change color

### ui.R
Define the button in ui.R

```
fluidRow(
        column(width = 12, offset = 1,
               uiOutput("updatetsneParametersButton")
               # actionButton("updatetsneParameters", "apply changes", width = '80%', 
               #              style = "color: #fff; background-color: #A00272; border-color: #2e6da4")
        )
      )
```

### reactives.R
in reactives.R, i.e. the reactive store the parameters used in the .schnappsEnv

```
  .schnappsEnv$calculated_gQC_tsneDim = gQC_tsneDim
  .schnappsEnv$calculated_gQC_tsnePerplexity <- gQC_tsnePerplexity
  .schnappsEnv$calculated_gQC_tsneTheta <- gQC_tsneTheta
  .schnappsEnv$calculated_gQC_tsneSeed <- gQC_tsneSeed

```

### outputs.R
in outputs.R create an observer that reacts to the input button and parameters and stores the current values

```
observe({
  if (DEBUG) cat(file = stderr(), "observe tsneVars\n")
  input$updatetsneParameters
  assign("gQC_tsneDim", input$gQC_tsneDim, envir = .schnappsEnv)
  assign("gQC_tsnePerplexity", input$gQC_tsnePerplexity, envir = .schnappsEnv)
  assign("gQC_tsneTheta", input$gQC_tsneTheta, envir = .schnappsEnv)
  assign("gQC_tsneSeed", input$gQC_tsneSeed, envir = .schnappsEnv)
  output$updatetsneParametersButton <- updateButtonUI(name = "updatetsneParameters",
                                                      variables = c("gQC_tsneDim", "gQC_tsnePerplexity", "gQC_tsneTheta", "gQC_tsneSeed"  ) )
})

```

