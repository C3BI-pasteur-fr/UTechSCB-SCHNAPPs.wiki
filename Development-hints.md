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
it has to be placed after checking that the results are good.
the already used parameters are stored in the .schnappsEnv in a variable that starts with "calculated_" and ends with the variable name as used in input.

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
  out <- tsne()
  if (is.null(out)) {
    # set one parameter to something not possible to deactivate button/or choose different
    .schnappsEnv$calculated_gQC_tsneDim = "NA"
  }

  assign("gQC_tsneDim", input$gQC_tsneDim, envir = .schnappsEnv)
  assign("gQC_tsnePerplexity", input$gQC_tsnePerplexity, envir = .schnappsEnv)
  assign("gQC_tsneTheta", input$gQC_tsneTheta, envir = .schnappsEnv)
  assign("gQC_tsneSeed", input$gQC_tsneSeed, envir = .schnappsEnv)
  # Here, we create the actual button
  output$updatetsneParametersButton <- updateButtonUI(name = "updatetsneParameters",
                                                      variables = c("gQC_tsneDim", "gQC_tsnePerplexity", "gQC_tsneTheta", "gQC_tsneSeed"  ) )
})

```

