# twine

## English introduction

> Utility for publishing Python packages on PyPI.
> More information: <https://twine.readthedocs.io/en/stable/#commands>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Upload to PyPI:

`twine upload dist/*`

- EN (no matching Chinese example): Upload to the Test PyPI [r]epository to verify things look right:

`twine upload -r testpypi dist/*`

- EN (no matching Chinese example): Upload to PyPI with a specified [u]sername and [p]assword:

`twine upload -u {{username}} -p {{password}} dist/*`

- EN (no matching Chinese example): Upload to an alternative repository URL:

`twine upload --repository-url {{repository_url}} dist/*`

- EN (no matching Chinese example): Check that your distribution's long description should render correctly on PyPI:

`twine check dist/*`

- EN (no matching Chinese example): Upload using a specific pypirc configuration file:

`twine upload --config-file {{configuration_file}} dist/*`

- EN (no matching Chinese example): Continue uploading files if one already exists (only valid when uploading to PyPI):

`twine upload --skip-existing dist/*`

- EN (no matching Chinese example): Upload to PyPI showing detailed information:

`twine upload --verbose dist/*`
