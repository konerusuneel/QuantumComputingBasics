
First run “conda activate qiskit-env” from terminal to activate qiskit env

jupyter kernelspec list

python -m pip install ipykernel

python -m ipykernel install --user --name qiskit-env --display-name "Python (qiskit-env)"

jupyter kernelspec list
To launch the browser UI for Jupyter:
jupyter notebook


To change default kernel in files:
for file in `ls *.ipynb'
do
jq '.metadata.kernelspec.name="qiskit-env" |
    .metadata.kernelspec.display_name="Python (qiskit-env)"' \
    $file > tmp_${file} && mv tmp_${file} ${file}
done

