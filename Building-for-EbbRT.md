This is just a simple guideline using fetalReconstruction as an example for how to go ahead and building a small app for EbbRT.

1. Decided to extract the StackRegistration function to port to EbbRT:  
     #define NOMINMAX
     #define _USE_MATH_DEFINES

     #include <irtkImage.h>
     #include <irtkTransformation.h>
     #include <irtkGaussianBlurring.h>

     #include <vector>

     #include <irtkResampling.h>
     #include <irtkRegistration.h>
#include <irtkImageRigidRegistration.h>
#include <irtkImageRigidRegistrationWithPadding.h>
#include <irtkImageFunction.h>
#include <irtkTransformation.h>
#include <math.h>
#include <stdlib.h>

using namespace std;

class EbbParallelStackRegistrations {
    vector<irtkRealImage>& stacks;
    vector<irtkRigidTransformation>& stack_transformations;
    irtkGreyImage& target;
    irtkRigidTransformation& offset;
    bool externalTemplate;
    int templateNumber;

public:
    EbbParallelStackRegistrations(vector<irtkRealImage>& _stacks,
			     vector<irtkRigidTransformation>& _stack_transformations,
			     int _templateNumber,
			     irtkGreyImage& _target,
			     irtkRigidTransformation& _offset,
			     bool _externalTemplate = false) :
	
	stacks(_stacks),
	stack_transformations(_stack_transformations),
	target(_target),
	offset(_offset) {
	    templateNumber = _templateNumber,
		externalTemplate = _externalTemplate;
	}
	
	void run()
	{
	    for (size_t i = 0; i != 1; ++i)
	    {
		//do not perform registration for template
		if (i == templateNumber)
		    continue;
		
		//rigid registration object
		irtkImageRigidRegistrationWithPadding registration;
		//irtkRigidTransformation transformation = stack_transformations[i];
		
		//set target and source (need to be converted to irtkGreyImage)
		irtkGreyImage source = stacks[i];
		
		//include offset in trasformation   
		irtkMatrix mo = offset.GetMatrix();
		irtkMatrix m = stack_transformations[i].GetMatrix();
		m = m*mo;
		stack_transformations[i].PutMatrix(m);
		
		//perform rigid registration
		registration.SetInput(&target, &source);
		registration.SetOutput(&stack_transformations[i]);
		if (externalTemplate)
		{
		    registration.GuessParameterThickSlicesNMI();
		}
		else
		{
		    registration.GuessParameterThickSlices();
		}
		registration.SetTargetPadding(0);
		registration.Run();
		
		mo.Invert();
		m = stack_transformations[i].GetMatrix();
		m = m*mo;
		stack_transformations[i].PutMatrix(m);
	    }
	}
};
    

#ifdef __TEST_APP__


vector<irtkRealImage> vs;
vector<irtkRigidTransformation> vt;
irtkGreyImage target;
irtkRigidTransformation rt;

int
main(int argc, char **argv)
{
  EbbParallelStackRegistrations reg(vs, vt, 0, target, rt);
  reg.run();
}
    