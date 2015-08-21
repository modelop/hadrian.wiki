# Tutorial 4: executing a model in Hadrian-Standalone

## Before you begin...

[Download the Hadrian-Standalone jar-with-dependencies](https://github.com/opendatagroup/hadrian/wiki/Installation#case-2-you-want-to-use-pre-built-jar-files-for-one-of-the-hadrian-containers). This article was tested with Hadrian 0.7.1; newer versions should work with no modification (other than version numbers in file names).

Check the JAR by printing its help message.

    java -jar $HADRIAN_STANDALONE_JAR --help    
     
    Usage: java -jar hadrian-standalone.jar [options] engineFileName.pfa|json|yaml|yml|py [inputFile.json|avro]

      -n <value> | --numberOfEngines <value>
            number of engines to run (default: 1)
      -i <value> | --inputFormat <value>
            input format: "avro" (default), "json", "json+schema", "csv", "csv+header"
      -o <value> | --outputFormat <value>
            output format: "avro" (default), "json", "json+schema", "csv", or "csv+header"
      -s baseNameOrPath | --saveState baseNameOrPath
            base file name for saving the scoring engine state (a directory, file name prefix, or both)
      --printTime
            print average time of action to standard error (approximately every 10 seconds, does not include data input/output)
      --debug
            print out auto-generated Java code for PFA engine
      engineFileName.pfa|json|yaml|yml|py
            scoring engine encoded in PFA (pfa|json|yaml|yml) or Python (py)
      inputFile.json|avro
            optional input files (if omitted, data are taken from standard input)
      --help
            print this help message

    Hadrin standalone runs a PFA-encoded scoring engine as a standard
    input to standard output process.  If multiple engines are specified,
    these engines run in parallel and may share state.  If a --saveState
    option is provided, the final state is written to a file at the end of
    input.

If you completed [Tutorial 2](Tutorial-Small-Model-R), you would have created `myModel.pfa` and `myData.jsons` that we'll use in this tutorial. If you haven't, [download myModel.pfa](/public/model/myModel.pfa) and [download myData.jsons](/public/model/myData.jsons).

