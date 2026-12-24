Patient Control Panel
---------------------

The patient settings are saved only by a request that carries a valid
authenticator, whatever its method is. The form does not disable the
automatic CSRF check of plone.protect, which discards the save otherwise.

Running this test from the buildout directory:

    bin/test test_textual_doctests -t PatientControlPanel

Test Setup
..........

Needed Imports:

    >>> import transaction
    >>> from bika.lims import api
    >>> from plone.app.testing import setRoles
    >>> from plone.app.testing import TEST_USER_ID
    >>> from Products.CMFCore.Expression import Expression
    >>> from senaite.patient.upgrade.v01_06_000 import import_controlpanel
    >>> from six.moves.urllib.parse import urlencode

Functional Helpers:

    >>> def get_gender_visible():
    ...     transaction.begin()
    ...     return api.get_registry_record("senaite.patient.gender_visible")

    >>> def open_controlpanel():
    ...     browser.open(controlpanel_url)
    ...     return browser.getForm(id="form", index=0)

    >>> def get_configlet():
    ...     controlpanel = api.get_tool("portal_controlpanel")
    ...     configlets = controlpanel.listActions()
    ...     return [c for c in configlets if c.getId() == "senaite.patient"][0]

    >>> def get_icon_expr():
    ...     return get_configlet().icon_expr.text

    >>> def set_gender_visible(form, visible):
    ...     control = form.getControl(name="form.widgets.gender_visible:list")
    ...     control.value = visible and ["selected"] or []

Variables:

    >>> portal = self.portal
    >>> controlpanel_url = portal.absolute_url() + "/@@patient-controlpanel"

The settings can be managed by a lab manager:

    >>> setRoles(portal, TEST_USER_ID, ["LabManager"])
    >>> transaction.commit()
    >>> browser = self.getBrowser()


Save with the authenticator
...........................

The form carries an authenticator:

    >>> get_gender_visible()
    True

    >>> form = open_controlpanel()
    >>> form.getControl(name="_authenticator").value != ""
    True

The lab manager saves the form as usual:

    >>> set_gender_visible(form, False)
    >>> form.getControl(name="form.buttons.save").click()
    >>> "Changes saved" in browser.contents
    True

    >>> get_gender_visible()
    False

    >>> form = open_controlpanel()
    >>> set_gender_visible(form, True)
    >>> form.getControl(name="form.buttons.save").click()
    >>> get_gender_visible()
    True


Save with a wrong authenticator
...............................

plone.protect discards the save. It does so after the form has run, so the
request gets the usual answer of the form, and the error only goes to the
log:

    >>> form = open_controlpanel()
    >>> set_gender_visible(form, False)
    >>> form.getControl(name="_authenticator").value = "invalid"
    >>> form.getControl(name="form.buttons.save").click()

    >>> get_gender_visible()
    True


Save on a GET request without the authenticator
...............................................

Send the values of the form in the query string of a GET request, with the
save button and without the authenticator:

    >>> form = open_controlpanel()
    >>> set_gender_visible(form, False)
    >>> fields = [(name, value) for name, value
    ...           in form._form.submit_fields("form.buttons.save")
    ...           if name != "_authenticator"]
    >>> ("form.buttons.save", "Save") in fields
    True
    >>> token = form.getControl(name="_authenticator").value

plone.protect discards the save and asks the user to confirm the action:

    >>> browser.open(controlpanel_url + "?" + urlencode(fields))
    >>> "@@confirm-action" in browser.url
    True

    >>> get_gender_visible()
    True

The same request with the authenticator of the user saves the form:

    >>> fields.append(("_authenticator", token))
    >>> browser.open(controlpanel_url + "?" + urlencode(fields))
    >>> get_gender_visible()
    False

Restore the setting:

    >>> form = open_controlpanel()
    >>> set_gender_visible(form, True)
    >>> form.getControl(name="form.buttons.save").click()
    >>> get_gender_visible()
    True


The icon of the control panel
.............................

CMFCore rewrites the icon expression of a control panel that has no expression
type, such as `string:`, when it lists the control panels. That is a write
while a page renders, which plone.protect refuses on every visit. So the icon
expression of the patient control panel has one:

    >>> icon_expr = "string:${portal_url}/senaite_theme/icon/patient"
    >>> get_icon_expr() == icon_expr
    True

A site installed before has an icon expression without one:

    >>> get_configlet().icon_expr = Expression("senaite_theme/icon/patient")
    >>> get_icon_expr()
    'senaite_theme/icon/patient'

The upgrade step imports the control panel again, with the expression type:

    >>> import_controlpanel(api.get_tool("portal_setup"))
    >>> get_icon_expr() == icon_expr
    True
